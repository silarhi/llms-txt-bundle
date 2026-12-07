---
title: From an event listener
description: Add links to llms.txt from a LlmsTxtPopulateEvent listener.
sidebar:
    order: 2
---

```php
// src/EventListener/LlmsTxtListener.php
namespace App\EventListener;

use App\Repository\ProjectRepository;
use Silarhi\LlmsTxtBundle\Event\LlmsTxtPopulateEvent;
use Symfony\Component\EventDispatcher\Attribute\AsEventListener;
use Symfony\Component\Routing\Generator\UrlGeneratorInterface;

final readonly class LlmsTxtListener
{
    public function __construct(
        private UrlGeneratorInterface $urlGenerator,
        private ProjectRepository $projectRepository,
    ) {
    }

    #[AsEventListener]
    public function __invoke(LlmsTxtPopulateEvent $event): void
    {
        $document = $event->getDocument();

        foreach ($this->projectRepository->findBy(['published' => true]) as $project) {
            $document->addLink(
                'Projects',
                $this->urlGenerator->generate('project_show', ['slug' => $project->getSlug()], UrlGeneratorInterface::ABSOLUTE_URL),
                $project->getName(),
                $project->getSummary(), // optional description
            );
        }
    }
}
```

The document can also be changed as a whole: `setTitle()`, `setSummary()`, `setDetails()`, or
`section('Projects')->addLink(new Link(...))`. Sections keep the order of their first use, except `Optional`
([its links can be skipped](https://llmstxt.org/#format) when a shorter context is needed), which always comes last.
The [document reference](/reference/document/) lists the methods.

Your listeners run at priority `0` by default, after the [route options](/guides/route-options/) (`128`): set a
`priority` on `#[AsEventListener]` to order them with the [link providers](/guides/link-providers/).

:::tip
Keep the file consistent with your sitemap: add the pages you index, not the `noindex` ones.
:::
