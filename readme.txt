=== Parcelamento Personalizado para WooCommerce ===
Contributors: fredpiuma
Tags: woocommerce, parcelamento, installments, pix, discounts
Requires at least: 6.0
Tested up to: 7.1
Requires PHP: 7.4
Stable tag: 6.2.0
License: GPLv2 or later
License URI: https://www.gnu.org/licenses/gpl-2.0.html

Exibe parcelamento, descontos e juros por forma de pagamento em lojas WooCommerce.

== Description ==

Exibe a melhor parcela, a tabela de parcelamento, o preço no Pix e no boleto, as bandeiras de cartão, o desconto por quantidade e os descontos ou juros por forma de pagamento, inclusive no checkout. Inclui widgets para Elementor e shortcodes.

Fork open source do plugin Parcelas Customizadas para WooCommerce (obra original de MeuMouse.com), mantido por Frederico de Castro. Todos os recursos estão liberados, sem chave de licença.

Código-fonte, documentação e issues: https://github.com/fredpiuma/custom-installments-for-woocommerce

== Installation ==

1. Envie o arquivo `custom-installments-for-woocommerce.zip` em Plugins → Adicionar novo → Enviar plugin.
2. Ative o plugin.
3. Configure em WooCommerce → Parcelamento Personalizado.

Se o plugin Parcelas Customizadas para WooCommerce estiver ativo, desative-o antes. As configurações dele são aproveitadas.

== Changelog ==

= 6.2.0 - 2026-12-18 =
* As opções da aba Estilos voltam a ser a fonte da verdade: o CSS gerado a partir delas (preço, melhor parcela, Pix, economia no Pix, boleto e botão do popup, no computador e no celular) sempre vence o padrão do plugin.
* O novo visual agora é o padrão dessas opções. Quem tinha exatamente os padrões antigos é migrado uma única vez; qualquer personalização é preservada.
* Novo campo "Espaço entre os elementos" (página do produto e grade), com limpeza de cache ao salvar.

= 6.1.1 - 2026-12-18 =
* Parcelado e Pix agora herdam o tamanho da fonte da seção onde o bloco está (--wci-secondary-size passa a ser 1em), sem reduções no grid e no mobile.

= 6.1.0 - 2026-12-18 =
* Novo visual do bloco de preços: preço em destaque, parcelado e Pix na mesma escala (Pix só em verde), sem caixa colorida, espaçamento único por variável CSS (--wci-gap) e botão do popup como link discreto.
* Corrigido o parágrafo vazio que aparecia depois do preço na página de produto.

= 6.0.3 - 2026-12-18 =
* O logotipo agora é carregado do site fredericodecastro.com.br, para ficar sempre atualizado, com o arquivo local como alternativa.

= 6.0.2 - 2026-12-08 =
* Nome do plugin traduzido para o português (menu, telas do admin e README): Parcelamento Personalizado para WooCommerce.

= 6.0.1 - 2026-12-07 =
* Instruções de instalação no README e zip de instalação gerado automaticamente em cada release.

= 6.0.0 - 2026-10-03 =
* Primeira versão do fork open source (GPL-2.0-or-later).
* Todos os recursos Pro liberados; remoção do licenciamento.
* Atualizações via releases do GitHub.

Histórico completo em CHANGELOG.md.
