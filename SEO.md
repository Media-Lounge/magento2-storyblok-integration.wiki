Our Storyblok Integration provides features to help manage content for SEO:

## Custom SEO field

The "meta-fields" custom field is an example of an extra block that can be used in our Storyblok Space and our Magento 2 module provides support for it out of the box.

### Configuration

We can add our SEO field type as part of our page's schema, make sure to select "Plugin" under the Field **Type** and "meta-fields" as the **Custom Type**.

Now the page's title and meta description will be editable from Storyblok.

![SEO Custom Blocks](https://user-images.githubusercontent.com/661330/104092561-adc93880-527c-11eb-9ac0-a54b4a3d739f.png)

## Sitemap Integration

Our Storyblok Integration will automatically include pages in the Magento built-in sitemap generator so they can be indexed by search engines. You can change the **Frequency** and **Priority** under **Stores → Configuration → Catalog → XML Sitemap → Storyblok Options** in your Magento 2 admin area.

> By default only pages with the Content Type of "page" will be included in the sitemap.