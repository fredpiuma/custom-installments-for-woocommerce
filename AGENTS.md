# Custom Installments for WooCommerce

Plugin WordPress/WooCommerce que exibe parcelamento, descontos e juros por forma de pagamento. Arquivo principal: `custom-installments-for-woocommerce.php`. Repositório: `fredpiuma/custom-installments-for-woocommerce` (branch `main`). O autoloader do Composer fica versionado em `vendor/`.

## Versões e releases

Toda melhoria ou correção entregue vira uma versão nova publicada no GitHub. Não termine a tarefa sem o release.

1. Escolha a versão (SemVer): correção → `X.Y.Z+1`; recurso novo ou melhoria → `X.Y+1.0`; quebra de compatibilidade → `X+1.0.0`.
2. Atualize a versão em todos estes lugares: cabeçalho `Version:` e variável `$plugin_version` de `custom-installments-for-woocommerce.php`, e `Stable tag` (mais a entrada de changelog) do `readme.txt`. O workflow recusa o release se algum deles não bater com a tag.
3. Acrescente a entrada `## [X.Y.Z] - AAAA-MM-DD` no topo do `CHANGELOG.md` (abaixo de `[Unreleased]`, no idioma do arquivo, inglês) e o link de comparação no fim do arquivo.
4. Confira `php -l` nos arquivos PHP alterados.
5. Commit, push da `main`, e crie o release com as notas tiradas do CHANGELOG:
   `gh release create vX.Y.Z --title "Custom Installments for WooCommerce X.Y.Z" --notes-file <notas.md> --latest`
   (não anexe arquivos: o workflow `.github/workflows/release.yml` gera e anexa `custom-installments-for-woocommerce.zip` e `custom-installments-for-woocommerce-X.Y.Z.zip`).
6. Acompanhe o workflow: `gh run list --workflow release.yml -L 1` e `gh run watch <id> --exit-status`.
7. Confirme: `gh release view vX.Y.Z --json assets -q '.assets[].name'` lista os dois zips, e
   `curl -sIL -o /dev/null -w "%{http_code}" https://github.com/fredpiuma/custom-installments-for-woocommerce/releases/latest/download/custom-installments-for-woocommerce.zip` responde `200`.
8. Se o workflow falhar por erro no próprio workflow: corrija na `main` e recrie release e tag
   (`gh release delete vX.Y.Z --yes --cleanup-tag` + `gh release create`), porque o workflow usa o código da tag.

O atualizador do plugin (`inc/API/Updater.php`) lê o último release e usa o primeiro asset `.zip`; por isso o release precisa ter o zip anexado.
