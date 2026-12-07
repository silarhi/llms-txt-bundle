---
title: Installation
description: Install and register the LLMs.txt Bundle in a Symfony application.
sidebar:
    order: 1
---

## Requirements

- PHP 8.2+
- Symfony 6.4, 7.x or 8.x
- `symfony/framework-bundle` to register the bundle: the package does not install it, and the generator, the renderers
  and the dumpers work without it, see [without the bundle](#without-the-bundle)
- `symfony/console` for the `llms-txt:dump` and `debug:llms-txt` commands, `symfony/twig-bundle` for the Twig
  functions, `symfony/web-link` for the `Link` header of `discovery.link_header`

## Installation

```bash
composer require silarhi/llms-txt-bundle
```

With Flex, the recipe registers the bundle, imports its routes and creates `config/packages/llms_txt.yaml` with a
placeholder `title`: replace it with the name of your site.

Without Flex, register the bundle:

```php
// config/bundles.php
return [
    // ...
    Silarhi\LlmsTxtBundle\LlmsTxtBundle::class => ['all' => true],
];
```

Set the `title`, the H1 of the file: without it, `GET /llms.txt` throws a `MissingTitleException`, unless an
[event listener](/guides/event-listener/) sets it.

```yaml
# config/packages/llms_txt.yaml
llms_txt:
    title: 'Acme'
```

Import the routes serving `/llms.txt` and `/llms-full.txt` (which answers 404 until [enabled](/guides/llms-full/)):

```yaml
# config/routes/llms_txt.yaml
llms_txt:
    resource: '@LlmsTxtBundle/config/routes.php'
```

Every other option has a default: see the [configuration reference](/reference/configuration/).

## Your first llms.txt

```yaml
# config/packages/llms_txt.yaml
llms_txt:
    title: 'Acme'
    summary: 'Hiking and camping gear, shipped from Lyon.'
```

```php
// src/Controller/ContactController.php
namespace App\Controller;

use Silarhi\LlmsTxtBundle\Routing\LlmsTxtEntry;
use Symfony\Bundle\FrameworkBundle\Controller\AbstractController;
use Symfony\Component\HttpFoundation\Response;
use Symfony\Component\Routing\Attribute\Route;

final class ContactController extends AbstractController
{
    #[Route('/contact', name: 'contact', options: ['llms_txt' => new LlmsTxtEntry(title: 'Contact')])]
    public function contact(): Response
    {
        return $this->render('contact.html.twig');
    }
}
```

`GET /llms.txt` now lists the contact page:

```md
# Acme

> Hiking and camping gear, shipped from Lyon.

## Pages

- [Contact](https://example.com/contact)
```

Add the pages of your database from [a link provider](/guides/link-providers/), or dump the file:

```bash
php bin/console llms-txt:dump
```

## Without the bundle

:::note[Changed in 1.6]
Before 1.6, the package required `symfony/framework-bundle`. `LlmsTxt`, which holds the names of the files and routes,
was added in 1.6 too.
:::

An application without the framework or `symfony/dependency-injection` builds the services by hand, from an event
dispatcher and the router (the `llms_txt` route options):

```php
// bin/dump-llms-txt.php
use App\Repository\ProductRepository;
use Silarhi\LlmsTxtBundle\Controller\LlmsTxtController;
use Silarhi\LlmsTxtBundle\Event\LlmsTxtPopulateEvent;
use Silarhi\LlmsTxtBundle\EventListener\RouteOptionsListener;
use Silarhi\LlmsTxtBundle\LlmsTxt;
use Silarhi\LlmsTxtBundle\Service\Dumper;
use Silarhi\LlmsTxtBundle\Service\FullMarkdownRenderer;
use Silarhi\LlmsTxtBundle\Service\Generator;
use Silarhi\LlmsTxtBundle\Service\MarkdownRenderer;
use Symfony\Component\EventDispatcher\EventDispatcher;
use Symfony\Component\Filesystem\Filesystem;
use Symfony\Component\HttpFoundation\Request;
use Symfony\Component\Routing\RouterInterface;

// ...
$router = $container->get(RouterInterface::class);
$productRepository = $container->get(ProductRepository::class);

$dispatcher = new EventDispatcher();
$dispatcher->addSubscriber(new RouteOptionsListener($router, 'Pages')); // the routes carrying an "llms_txt" option
$dispatcher->addListener(LlmsTxtPopulateEvent::class, static function (LlmsTxtPopulateEvent $event) use ($productRepository): void {
    $event->getDocument()->addLinks('Products', $productRepository->links()); // a generator of Link, read while writing
});

$generator = new Generator($dispatcher, title: 'Acme', summary: 'Hiking and camping gear, shipped from Lyon.');
$publicDir = __DIR__ . '/../public';

// public/llms.txt, and public/llms-full.txt from the same listeners
(new Dumper($generator, new MarkdownRenderer(), new Filesystem(), $publicDir, LlmsTxt::FILENAME))->dump();
(new Dumper($generator, new FullMarkdownRenderer(), new Filesystem(), $publicDir, LlmsTxt::FULL_FILENAME))->dump();

// or serve it: the dumped file when there is one, built on the fly otherwise
$controller = new LlmsTxtController($generator, new MarkdownRenderer(), $publicDir, 'text/plain; charset=UTF-8', 3600, LlmsTxt::FILENAME, true);
$response = $controller(Request::createFromGlobals());
```

`$container` is your PSR-11 container (PHP-DI…), and `ProductRepository::links()` a method of yours yielding `Link`
objects.

`DumpCommand` (with `symfony/console`), `LlmsTxtExtension` (with `twig/twig`) and `MarkdownVersionListener` are built
the same way. What needs a container stays with the bundle class: the configuration, the `#[AsLlmsTxtLinkProvider]`
attribute (add a `LinkProviderListener` to the dispatcher instead), the routes of `routes.php`, the cache warmers and
Twig's escaping of the `*.md.twig` templates.
