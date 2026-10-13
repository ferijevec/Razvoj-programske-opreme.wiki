# Potek dela

Vsaka sprememba gre prek nove veje. Veja `main` je zaščitena, zato neposreden push ni mogoč.

1. Ustvarim vejo: `git switch -c ime-veje`
2. Spremembo commitam (po potrebi podpisano z `-S`) in naredim push.
3. Na GitHubu odprem pull request.
4. Počakam, da CI preverjanje `build` uspe.
5. Pull request združim in lokalno naredim `git pull` na `main`.

Commit sporočila so kratka in opisujejo, kaj se je spremenilo.