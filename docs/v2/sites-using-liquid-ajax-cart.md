---
title: Sites using Liquid Ajax Cart
layout: docs-v2
list_date: November 29, 2026
---

{%- assign sites = site.data.sites_using_lac -%}
{%- assign bullet_sites = sites | where: 'theme', 'Bullet' -%}
{%- assign etheryx_sites = sites | where: 'theme', 'Etheryx' -%}

# Sites using Liquid Ajax Cart

<p class="lead" markdown="1">
{{ sites.size }} live Shopify stores and two Shopify Theme Store themes use Liquid Ajax Cart.
The list was composed on {{ page.list_date }}.
</p>

Each site in the list was checked automatically:
it's a Shopify store, and the Liquid Ajax Cart code was found on its homepage or in its theme JavaScript files.
Stores change their themes, so some sites might not use the library anymore.

## Shopify themes

* [Bullet](https://themes.shopify.com/themes/bullet){:target="_blank"} by OpenThinking — {{ bullet_sites.size }} stores in the list;
* [Etheryx](https://themes.shopify.com/themes/etheryx){:target="_blank"} by OpenThinking — {{ etheryx_sites.size }} stores in the list.

## How to check a site

Open the site in a browser, open the developer tools console
(<kbd>F12</kbd> on Windows and Linux, <kbd>Cmd</kbd>+<kbd>Option</kbd>+<kbd>J</kbd> on macOS),
type `liquidAjaxCart` and press <kbd>Enter</kbd>.

If the site uses Liquid Ajax Cart, the console shows the [`liquidAjaxCart`](/v2/liquid-ajax-cart/) object.
Otherwise, it shows the `liquidAjaxCart is not defined` error.

In Liquid Ajax Cart v2, the `liquidAjaxCart.init` property is `true` once the library is initialized.

The `data-ajax-cart-section` attribute in the page HTML isn't enough as a proof:
some themes use the same attribute name for their own code.

## Sites

The sites from the [homepage](/) showcases come first, followed by the rest roughly sorted by popularity.

<ol class="sites-list">
{%- for s in sites %}
  <li><a href="{{ s.url }}" target="_blank" rel="nofollow noopener">{{ s.name }}</a></li>
{%- endfor %}
</ol>

<style>
  .sites-list {
    columns: 3 14rem;
    column-gap: 2rem;
    font-size: .875rem;
  }
  .sites-list li {
    break-inside: avoid;
  }
</style>

Is your store missing? [Submit your project](https://github.com/EvgeniyMukhamedjanov/liquid-ajax-cart/discussions/new?category=show-and-tell&title=New%20website:%20https://&body=Provide%20your%20website%20address,%20submit%20the%20form%20and%20give%20us%20a%20star%20to%20support!){:target="_blank"}.
