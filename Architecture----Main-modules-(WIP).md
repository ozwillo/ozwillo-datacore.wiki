## Business objects hierarchy

### Point of views and projects

* DCPointOfView (org.oasis.datacore.core.meta.pov) - I
  * Allows to navigate to models (and resources ?)
* DCPointOfViewBase < DCPointOfView - AC
  * Simple management class for names and versions and parents relationships
* DCProject < DCPointOfViewBase - C
  * Common projects definitions (oasis.main, oasis.meta, oasis.sample, oasis.sandbox)
  * forkedUris ?
  * frozenModelNames ?
  * allowedModelPrefixes ?
* DCUseCasePointOfView < DCPointOfView - I
  * Is it really used ?

### Models

* DCModelBase (org.oasis.datacore.core.meta.model) - AC
  * Has a project name and pointOfViewNames (plural !)
  * enforceIdFieldNames ?
  * isDefinition ?
  * isStorage ?
  * isMultiProjectStorage ?
  * isInstanciable ?
  * listeners (Resource type event listeners (that use this DCModelBase's name as topic)) : TO EXPLORE
  * isHistorizable ?
  * isContributable ?
* DCModel - C
  * Utility / builder class
* DCMixin - C
  * Utility / builder class
* DCContributionModel < DCModel - C
  * Only a delegate on DCModelBase ?!
* DCContributionMixin < DCMixin - C
  * oasis.contribution ?

### Resources (?)

* DCEntityBase (org.oasis.datacore.core.entity.model) - I
  * Base class for storing data
  * properties contains a list of DCFields ?
* DCEntity < DCEntityBase (org.oasis.datacore.core.entity.model) - C
  * Same as DCEntityBase, but with @Version-based optimistic locking enabled
  * Does it work (see javadoc inside)?
* HistorizedEntity < DCEntityBase (org.oasis.datacore.historization.service.impl) - C
  * Find usages
* DCField
  * Base (default ?) class for a model's field
* DCI18nField
* DCListField
* DCMapField
* DCResourceField

### Security

* DCSecurity (org.oasis.datacore.core.meta.model) - C
  * Security policy for its DCModel
  * NB. no guest mode (but apps can create their own system users for various purposes)
  * isGuestReadable ?
* DCContributionSecurity (org.oasis.datacore.core.meta.model.contribution) < DCSecurity
* DCUserImp < User (org.oasis.datacore.core.security) - C

## Project & Model services

* DCModelService (org.oasis.datacore.core.meta.model)
* DataModelServiceImpl (org.oasis.datacore.core.meta) < DCModelService
* EntityService (org.oasis.datacore.core.entity) - I
  * DCEntity (secured) CRUD service
* EntityServiceImpl < EntityService (org.oasis.datacore.core.entity) - C
  * To be read again to better understand how it works

## Query services

* EntityQueryService (org.oasis.datacore.core.entity) - I
  * LDPQL only for the moment
* EntityQueryServiceImpl (org.oasis.datacore.core.entity.query) - C
  * Dispatches between query engines
  * Really used (btw, there is only one query engine atm) ?
* EntityQueryEngineBase < EntityQueryService (org.oasis.datacore.core.entity.query) - AC
* NativeLdpEntityQueryEngineImpl < EntityQueryEngineBase (ozwillo-datacore-rest-server / org.oasis.datacore.core.entity.query.ldp) - C
  * Not actually used since LdpEntityQueryService is directly provided as REST by DatacoreApiImpl, but rather useful as an example of engine.
* LdpEntityQueryService (org.oasis.datacore.core.entity.query) - I

## Security services

* DatacoreSecurityService (org.oasis.datacore.core.security.service) - I
* DatacoreSecurityServiceImpl (org.oasis.datacore.core.security.service.impl) - I
  * Simple service to user management

## Documentation guidelines and roadmap

* General explanation of main objects (PoV, project, model, mixin, ...)
* Implementation status of core concepts : security / rights, contribution, event, historization
* Projets, model and resources APIs (ie what is sent through external APIs)
  * State and example usage of possible types