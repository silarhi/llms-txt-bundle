---
title: From route options
description: Add static pages to llms.txt with an llms_txt route option.
sidebar:
    order: 5
---

```php
// src/Controller/PageController.php
namespace App\Controller;

use Silarhi\LlmsTxtBundle\Model\Section;
use Silarhi\LlmsTxtBundle\Routing\LlmsTxtEntry;
use Symfony\Bundle\FrameworkBundle\Controller\AbstractController;
use Symfony\Component\HttpFoundation\Response;
use Symfony\Component\Routing\Attribute\Route;

final class PageController extends AbstractController
{
    #[Route('/contact', name: 'contact', options: ['llms_txt' => new LlmsTxtEntry(
        title: 'Contact',                      // required
        description: 'How to reach the team',  // optional
    )])]
    public function contact(): Response
    {
        return $this->render('page/contact.html.twig');
    }

    #[Route('/terms', name: 'terms', options: ['llms_txt' => new LlmsTxtEntry(title: 'Terms of use', section: Section::OPTIONAL)])]
    public function terms(): Response
    {
        return $this->render('page/terms.html.twig');
    }
}
```

:::note[Added in 1.2]
`LlmsTxtEntry`. Before 1.2, the option is an array: `options: ['llms_txt' => ['title' => 'Contact']]`.
:::

`section` defaults to `route_section`. Routes declared in YAML or XML take the same keys as an array:

```yaml
# config/routes.yaml
contact:
    path: /contact
    controller: App\Controller\PageController::contact
    options:
        llms_txt: { title: Contact, description: How to reach the team }
```

Only routes without mandatory parameters can carry the option: add the others from a
[link provider](/guides/link-providers/).

The [route option reference](/reference/attributes/#the-llms_txt-route-option) lists the keys.

## Markdown versions

:::note[Added in 1.5]
The `markdown` key, and the links to the Markdown versions.
:::

With [`markdown_versions`](/guides/markdown-versions/), the link points to the Markdown version of the page when it has
a URL of its own: the path of the route has a `{_format}`, and its requirement lists `md`. The URL is generated with
`_format: md`.

```php
// src/Controller/GuideController.php
namespace App\Controller;

use Silarhi\LlmsTxtBundle\Routing\LlmsTxtEntry;
use Symfony\Bundle\FrameworkBundle\Controller\AbstractController;
use Symfony\Component\HttpFoundation\Request;
use Symfony\Component\HttpFoundation\Response;
use Symfony\Component\Routing\Attribute\Route;

final class GuideController extends AbstractController
{
    #[Route('/guide.{_format}', name: 'guide', format: 'html', requirements: ['_format' => 'html|md'], options: [
        'llms_txt' => new LlmsTxtEntry(title: 'Guide'), // - [Guide](https://example.com/guide.md)
    ])]
    public function guide(Request $request): Response
    {
        return $this->render('guide.' . $request->getRequestFormat() . '.twig');
    }
}
```

An Accept-only page, without `{_format}` in its path, keeps the URL of the page. `markdown: false` keeps it too;
`markdown: true` forces the `.md` URL, which still needs a `{_format}` in the path.

## Invalid options

With `LlmsTxtEntry`, an empty title or section fails as soon as the routes load, `cache:warmup` included. The array
form is only checked when the file is generated: an empty title, an unknown key or a value of the wrong type fails the
requests of `/llms.txt` and `llms-txt:dump`, not the deployment.

## Excluding a route

A route without the option, or with `llms_txt: false`, stays out of the file: `false` overrides an option set on a
whole imported route collection.

## Caching

:::note[Changed in 1.3]
Before 1.3, every request of the file loaded the whole route collection.
:::

Reading the option means loading every route file of the application, which the router does not do in production. The
routes carrying it are cached in `%kernel.build_dir%/llms_txt_routes.php`, next to the compiled routes and invalidated
with them: in debug, changing a route file rebuilds it. `cache:warmup` writes it, so a read-only build directory works.
The URLs are still generated on each request, as they depend on the request context.
