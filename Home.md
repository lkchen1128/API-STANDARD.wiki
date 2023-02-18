# API Standard

## Tenets:
1.  Backward Compatibility 
> Our contract with our customers is sacrosanct. We will never violate that contract.
2.  We work backward from customer use cases.
3.  Highly Usable APIs, but sometimes make intentional trade-offs for security, availability, latency, or cost.
> usable, secure, available, fast and cheap 
4.  We create APIs that leverage a developer's existing knowledge
> This includes using consistent terminology, semantics, shapes, and industry standards.
5. We create APIs that are composable and consistent within and across services.
6. We create APIs that are self-describing and have a clear, specific purpose.
7. We create APIs with explicit and well-documented failure modes that are clear to customers.
8. We create APIs that fail gracefully and continue functioning even while downstream resources are not.

## Versioning
### Major Revision
### Minor Revision
Minor revision doesn't allow breaking changes
> Examples of changes that are NOT backwards compatible include:
> > New parameters required 
> > Changes in the shape or elements included in the response
> > Changes in latency or consistency (e.g. intentionally making your service response slower, e.g. operation goes from 1s to 20s. Improving > > > your service to be faster is not tied to version change) 
> > Calls that used to succeed now fail 

> Meida Type
> > > > Where can we define media type

## Batch Operations
### A batch operation MUST return a separate list for success and errors in the response. 

## Naming and common terms
We want our customers to be able to easily understand our APIs. To that end, field names, parameter names, and metric names are self-documenting. Most developers write code that leverages many APIs, and most customers consume multiple Advertising services. Arbitrary differences between service interfaces adds to customer confusion. It is much easier for customers to understand and adopt our services when we stay consistent with what they already know, both across Advertising API services and with commonly used terminology from the industry at large.

