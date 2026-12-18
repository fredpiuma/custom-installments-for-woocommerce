<p align="center">
  <a href="https://www.fredericodecastro.com.br/links"><img src="https://www.fredericodecastro.com.br/logo.webp" alt="Frederico de Castro" width="360"></a>
</p>

# Parcelamento Personalizado para WooCommerce

Plugin WordPress que exibe parcelamento, descontos e juros por forma de pagamento em lojas WooCommerce: melhor parcela, tabela de parcelas, preço no Pix e no boleto, bandeiras de cartão, desconto por quantidade e muito mais.

Software livre sob a licença **GPL-2.0-or-later**, com todos os recursos liberados e sem chave de licença. A única comunicação externa é a consulta de atualizações às releases deste repositório no GitHub.

> **English:** WordPress plugin that shows installments, discounts and interest per payment method on WooCommerce stores. Free software (GPL-2.0-or-later), every feature unlocked, no license key. The interface is in Brazilian Portuguese, with English and Spanish translations.

## Recursos

- Melhor parcela na página do produto e nas listagens, com ou sem juros
- Tabela de parcelamento, em popup ou sanfona, com juros global ou por parcela
- Descontos e juros por forma de pagamento (Pix, boleto, cartões e gateways do WooCommerce), inclusive no checkout
- Preço com desconto no Pix e no boleto, economia no Pix e emblemas de desconto
- Desconto por quantidade (global ou por produto)
- Bandeiras de cartão de crédito e débito
- Remoção da faixa de preço de produtos variáveis e atualização do preço pela quantidade
- Preço com desconto nos dados estruturados (Schema.org, Rank Math) e post meta para feeds XML
- Personalização de textos, ícones, cores e posições
- Widgets para Elementor e integrações com Astra, Woodmart, Xstore, Shoptimizer, Machic, Ricky, Tiered Pricing Table e Dynamic Pricing & Discounts

### Shortcodes

| Shortcode | Exibe |
| --- | --- |
| `[woo_custom_installments_modal]` | Formas de pagamento e parcelamento (popup/sanfona) |
| `[woo_custom_installments_card_info]` | Melhor parcela |
| `[woo_custom_installments_group]` | Grupo de preço completo |
| `[woo_custom_installments_table_installments]` | Tabela de parcelamento |
| `[woo_custom_installments_pix_container]` | Forma de pagamento Pix |
| `[woo_custom_installments_ticket_container]` | Forma de pagamento boleto |
| `[woo_custom_installments_credit_card_container]` | Bandeiras de cartão de crédito |
| `[woo_custom_installments_debit_card_container]` | Bandeiras de cartão de débito |
| `[woo_custom_installments_ticket_discount_badge]` | Emblema de desconto no boleto |
| `[woo_custom_installments_pix_info]` | Informação de desconto no Pix |
| `[woo_custom_installments_economy_pix_badge]` | Emblema de economia no Pix |
| `[woo_custom_installments_get_price_on_pix]` | Preço no Pix |
| `[woo_custom_installments_get_price_on_ticket]` | Preço no boleto |
| `[woo_custom_installments_get_economy_pix_price]` | Valor economizado no Pix |
| `[woo_custom_installments_sale_badge]` | Emblema de promoção |

## Requisitos

- WordPress 6.0+
- WooCommerce 9.0+
- PHP 7.4+

## Instalação

**[Baixar o plugin (zip da última versão)](https://github.com/fredpiuma/custom-installments-for-woocommerce/releases/latest/download/custom-installments-for-woocommerce.zip)**

Esse zip tem só os arquivos do plugin. Não use o "Source code (zip)" do GitHub para instalar: ele traz arquivos de desenvolvimento e a pasta fica com o nome errado.

### Pelo painel do WordPress

1. Baixe o zip pelo link acima.
2. Em **Plugins → Adicionar novo → Enviar plugin**, escolha o arquivo e clique em **Instalar agora**.
3. Ative o **Parcelamento Personalizado para WooCommerce** e configure em **WooCommerce → Parcelamento Personalizado**.

### Pelo WP-CLI

```bash
wp plugin install https://github.com/fredpiuma/custom-installments-for-woocommerce/releases/latest/download/custom-installments-for-woocommerce.zip --force --activate
```

O mesmo comando instala e atualiza: o `--force` substitui a versão instalada pela última.

### Atualizações

As atualizações seguintes aparecem no painel do WordPress como as de qualquer outro plugin. Na aba **Sobre** é possível ativar as atualizações automáticas, e na lista de plugins há o link **Verificar atualizações**.

### Migrando do Parcelas Customizadas para WooCommerce

Options, metadados de produtos, hooks e shortcodes mantêm os mesmos nomes, por isso as configurações existentes são aproveitadas:

1. Desative o plugin *Parcelas Customizadas para WooCommerce*.
2. Instale e ative o *Parcelamento Personalizado para WooCommerce*.

Os dois plugins não rodam ao mesmo tempo. Enquanto o original estiver ativo, este exibe um aviso e não é carregado.

## Fator de multiplicação (PagSeguro)

O PagSeguro informa os juros como um fator de multiplicação sobre o valor total. Para converter esse fator em percentual de juros, use `juros (%) = (fator − 1) × 100`. Exemplo: o fator `1,0459` equivale a `4,59%`. Informe os percentuais em **Geral → Definir taxa de juros por parcela**.

## Desenvolvimento

O autoloader do Composer fica versionado em `vendor/`, então o plugin roda direto do repositório. Depois de criar ou mover classes, gere-o novamente:

```bash
composer dump-autoload -o
```

O carregamento automático das classes depende do classmap otimizado (`vendor/composer/autoload_classmap.php`).

### Publicando uma versão

Toda melhoria ou correção vira uma versão nova. O passo a passo (versão em todos os arquivos, `CHANGELOG.md`, `gh release create` e conferência do zip) está na seção **Versões e releases** do [AGENTS.md](AGENTS.md). O workflow **Release** gera e anexa os zips ao publicar o release, e a partir daí as lojas recebem a atualização.

## Licença e créditos

- Copyright (C) MeuMouse.com, autora da obra original, *Parcelas Customizadas para WooCommerce*.
- Copyright (C) 2026 [Frederico de Castro](https://www.fredericodecastro.com.br/links), pelas modificações e pela manutenção deste fork.

Este programa é software livre: você pode redistribuí-lo e/ou modificá-lo sob os termos da GNU General Public License, conforme publicada pela Free Software Foundation, na versão 2 da Licença ou (a seu critério) em qualquer versão posterior. Veja [LICENSE](LICENSE).

Este é um fork independente, sem afiliação com MeuMouse.com nem endosso dela. "WooCommerce" é marca registrada da Automattic Inc. As bandeiras de pagamento são marcas de seus respectivos titulares.

---

### Precisa de uma solução sob medida para a sua loja?

Desenvolvo plugins, integrações e melhorias para WordPress e WooCommerce, do checkout ao pós-venda. Me conte o que você precisa e vamos encontrar o melhor caminho para o seu projeto.

**Frederico de Castro** · Senior Web Developer & Software Architect

[![Fale comigo no WhatsApp](https://img.shields.io/badge/Fale_comigo_no_WhatsApp-25D366?style=for-the-badge&logo=whatsapp&logoColor=white)](https://wa.me/5511914636944)
[![E-mail](https://img.shields.io/badge/E--mail-D14836?style=for-the-badge&logo=gmail&logoColor=white)](mailto:contato@fredericodecastro.com.br)
[![Site](https://img.shields.io/badge/Site-1F2937?style=for-the-badge&logo=googlechrome&logoColor=white)](https://www.fredericodecastro.com.br/links/)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge)](https://www.linkedin.com/in/fredericodecastro/)
[![Telegram](https://img.shields.io/badge/Telegram-2CA5E0?style=for-the-badge&logo=telegram&logoColor=white)](https://t.me/fredericomdecastro)
