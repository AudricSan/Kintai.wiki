# Sécurité d’un bundle

🌐 [English](Bundle-Security) · **Français** · [日本語](バンドルのセキュリティ)

**Pour qui :** les auteurs de bundles. Les règles qui évitent de montrer des données à la mauvaise personne, et celles que le navigateur impose à vos vues.

## Protéger chaque route

`permission:` ne fait que **nommer** le droit nécessaire à une route. Ce sont les middlewares qui le vérifient : chaque groupe a donc besoin des deux.

```php
$router->group('/coffee-fund', function ($r) {
    $r->get('', [CoffeeFundController::class, 'index'], permission: 'coffee_fund.view');
}, middleware: [AuthMiddleware::class, PermissionMiddleware::class]);
```

Pour les routes `/api/…`, utilisez `ApiAuthMiddleware` et `ApiPermissionMiddleware`.

Après la version 0.3.16, une route qui déclare une permission sans les deux middlewares, dans cet ordre, répond 403 à tout le monde, Owner compris. Jusqu’à la 0.3.16, elle était ouverte à tous. Une route sans `permission:`, ou avec `'public'`, reste servie telle quelle : sans `AuthMiddleware`, n’importe qui l’ouvre, et sans `PermissionMiddleware`, `managed_store_ids` n’est jamais défini et votre contrôleur le lit comme « tous les magasins ». Le `ContractTest` généré signale les deux erreurs.

## Le contrat de périmètre RBAC : `managed_store_ids`

Chaque route web que votre bundle enregistre sous `middleware: [AuthMiddleware::class, PermissionMiddleware::class]` doit déclarer une `permission:` — soit une clé précise de `PermissionCatalog`, soit `'public'` (une route volontairement sans contrôle, par ex. une page en libre-service ou agrégée ; omettre `permission:` revient au même). `PermissionMiddleware` en déduit un attribut de requête, `managed_store_ids`, que chaque contrôleur en aval doit lire plutôt que de le recalculer :

- **`null`** — sans restriction. Soit l'utilisateur est Owner, soit son rôle accorde la permission de votre route avec la portée « tous les magasins » cochée (`role_permissions.scope = 'global'`) — ce qui peut arriver même quand l'*affectation* qui le lie à ce rôle est elle-même limitée à son magasin. Les deux cas veulent dire exactement la même chose : aucun filtrage par magasin.
- **`int[]`** — limité exactement à ces identifiants de magasin.

**L'erreur qui réintroduit ce bogue à chaque fois** : écrire `$request->getAttribute('managed_store_ids') ?? []` au lieu de tester `=== null`. Cela paraît anodin parce que plusieurs méthodes de dépôt du Core traitent un filtre *vide* comme « pas de filtre » — si bien qu'une requête de liste en aval peut continuer à « marcher » par hasard — mais la lecture suivante de cette même valeur écrasée (une liste déroulante de magasins, un contrôle d'accès `in_array($storeId, $managedIds)`) voit « aucun magasin », pas « tous les magasins », et casse. Cette erreur exacte a été livrée dans `DailyReportController::indexAll()` de `kintai-bundle-daily-report` (corrigée dans `fix/global-scope-permission-store-filter`) — traitez toujours `null` comme une branche à part entière, à l'image de `is_admin`, jamais comme quelque chose qu'un repli `??` peut absorber.

Ne recalculez pas cette logique vous-même. Réutilisez le trait du contrat `kintai\Contract\Http\Concerns\HasAdminAccess` — `managedIds(Request $request): ?array`, `availableStores(?array $managedIds): array`, `assertStoreAccess(Request $request, int $storeId): void`, `assertAnyStoreAccess(Request $request, array $storeIds): void` — le trait qu'utilise le contrôleur d'administration de chaque bundle officiel (voir `StorePhotoController` dans `kintai-bundle-store-photos` pour un exemple réel). Il gère déjà correctement le cas `null` ; un équivalent écrit à la main dans votre contrôleur est exactement la manière dont cette famille de bogues revient, un bundle à la fois.

Si votre bundle doit servir un **fichier téléversé** (une image, un PDF, une pièce jointe) derrière cette même autorisation, ne construisez pas votre propre route de service de fichiers — pointez vers la route `/storage/{path*}` de Kintai (nom de route `storage.file`), qui applique déjà `managed_store_ids` (`StorageFileController::assertPathStoreAccess()`) ainsi que son propre confinement des chemins de téléversement et sa liste blanche de types MIME. Une route parallèle duplique une logique d'autorisation que le Core possède déjà, hors de la couverture de ses propres tests.

## Content Security Policy : pas de scripts en ligne

Kintai envoie `script-src 'self' 'nonce-…'` (`SecurityHeadersMiddleware`) : le navigateur n'exécute que les scripts servis par Kintai lui-même, ou un `<script>` en ligne portant le nonce de la requête courante. **Les attributs d'événement en ligne (`onclick=`, `onchange=`, `onsubmit=`, `oninput=`…) et les liens `javascript:` sont bloqués**, sans bruit — le bouton ne fait simplement rien, sans aucune erreur côté serveur. Une vue de bundle ne doit donc pas en utiliser.

- **`<script>` en ligne** — seulement si c'est vraiment nécessaire, avec le nonce de la requête : `<script nonce="<?= csp_nonce() ?>">…</script>`. Un bloc de données `<script type="application/json">` n'est pas exécuté et n'a pas besoin de nonce. Préférez un fichier dans `public/js/` de votre bundle (chargé avec `bundle_asset()`), qui n'a besoin de rien.
- **Attributs d'événement** — remplacez-les par des attributs déclaratifs `data-*`, gérés par `public/assets/js/modules/csp-actions.js` (chargé par le layout de l'application) :

| Au lieu de | Écrivez |
|---|---|
| `onclick="doThing()"` | `data-on-click="doThing"` |
| `onclick="doThing('a', 2)"` | `data-on-click="doThing" data-args='["a", 2]'` |
| `onchange="doThing(this.value)"` | `data-on-change="doThing" data-args='["@value"]'` (`"@this"`, `"@value"`, `"@checked"` sont remplacés à l'appel) |
| `onchange="this.form.submit()"` | `data-submit-on-change` |
| `onchange="document.getElementById('f').submit()"` | `data-submit-form="f"` |
| `onclick="location.href='/x'"` | `data-goto="/x"` (http/https uniquement) |
| `onclick="event.stopPropagation()"` | `data-stop-propagation` |
| `onclick="window.print()"` | `data-on-click="@print"` (aussi `@close`, `@select`, `@removeParent`, `@copy`) |
| `onsubmit="return confirm('…')"`, `onclick="return confirm('…')"` | `data-confirm="…"` sur le `<form>` ou sur le bouton d'envoi (fenêtre de confirmation globale) |
| `Button::attrs(['onclick' => 'f()'])` | `Button::attrs(['data-on-click' => 'f'])` |

`data-on-*` n'appelle qu'une **fonction que vous avez définie vous-même** sur `window` (une déclaration de fonction dans votre script, ou `window.f = …`) : les fonctions natives du navigateur comme `eval` ou `setTimeout` sont volontairement refusées, pour qu'un attribut injecté ne devienne pas un moyen d'exécuter du code. Les valeurs d'attributs de `Button`/`Modal` sont déjà échappées par le composant — passez la valeur brute, pas le résultat de `htmlspecialchars()`.

### Styles dynamiques : pas de `style="…"`

La même règle s'applique aux styles depuis le contrat 1.22 : la CSP envoie `style-src 'self' 'nonce-…'` (sans `'unsafe-inline'`), si bien qu'un attribut `style="…"` est ignoré par le navigateur et qu'un bloc `<style>` ne s'applique qu'avec le nonce — sans bruit, comme pour les scripts. **Changement cassant pour les bundles écrits avant 1.22** qui utilisent encore `style="…"` : leurs couleurs, largeurs et positions sont perdues jusqu'à leur migration. La présentation fixe va dans le CSS de votre bundle. Une valeur connue seulement au rendu (couleur choisie par l'utilisateur, hauteur d'une barre, pourcentage) passe par `style_class()` (contrat 1.22), qui renvoie une classe portant ces déclarations :

```php
<div class="bar <?= style_class(['height' => $h . 'px', 'background' => $color]) ?>"></div>
<span class="avatar-chip <?= style_class(['--chip-bg' => $user['color']]) ?>"></span>
```

Les règles sont collectées pendant la requête et émises dans un seul `<style nonce="…">` par le layout. Une page rendue **sans** layout (vue d'impression, aperçu PDF) doit les émettre elle-même avec `<?= inline_styles() ?>` juste avant `</body>`, et mettre le nonce sur ses propres blocs `<style>` : `<style nonce="<?= csp_nonce() ?>">`. Les valeurs sont filtrées (lettres, chiffres, `#`, `%`, `.`, `,`, `-`, espaces et parenthèses seulement) : tout le reste est écarté, si bien qu'une donnée saisie ne peut pas sortir de la règle. Modifier `element.style.x` en JavaScript n'est pas concerné par la CSP et reste permis ; construire du HTML avec un attribut `style="…"` en JavaScript ne l'est pas.

---
Voir aussi : [Tester un bundle](Tester-un-bundle), [Données et vues d’un bundle](Donnees-et-vues-d-un-bundle)
