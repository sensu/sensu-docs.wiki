### Guide template
Basic guides in the format How to X with Y. This is the place where we tell users what they need to know before they even get started. They should provide an easy introduction into the design/architecture/purpose of Sensu, along with a gentle introduction to features and terminology. Examples use sensuctl in order to cover the most common use cases.

```
## What are Sensu X?

Explain what is X and the basic concepts associated to it.

## Why use X?

When to use X / common use cases.

## Using z to do Y

Quick guide on how to create X, with maybe one or two examples max. We should provide examples with sensuctl that uses flag parameters so users can copy/paste them.

We don’t need to explain how to update/delete/list the given resource, that would be the job of the sensuctl reference guide.

## Next steps
Recommended reading around possible interactions of X with other resources (e.g. checks & assets), further steps, etc.
```

### Reference template
The reference documentation is comprehensive and pretty dry compared to the overview guides. We use JSON objects (that are compatible with the upcoming sensuctl create command) in order to do in-depth explanations of each object type. We should also have a New and improved section that covers the difference between the same object in 1.x & 2.x.

```
## How do X work?

Explain in details how X works (e.g. How are events created?)

## New and improved X

Cover the difference between X in Sensu 1 & Sensu 2

## X specification

In-depth explanations of each attribute

## X Examples

Complete examples of X in JSON format
```

These templates originated with the Sensu 2.x documentation structure doc by Mercedes Coyle.
