# WORK IN PROGRESS

An object in the repository (`qb98mf449`) gets assigned one or more `Hydra::AccessControls::Permission` (`4635f850-afe2-47b8-a787-3ff12916fecf`), which has this RDF:

```rdf
@prefix rdfs: <http://www.w3.org/2000/01/rdf-schema#> .
@prefix ns001: <info:fedora/fedora-system:def/model#> .
@prefix ns008: <http://www.w3.org/ns/auth/acl#> .
@prefix rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#> .
@prefix fedora: <http://fedora.info/definitions/v4/repository#> .
@prefix ldp: <http://www.w3.org/ns/ldp#> .

<http://127.0.0.1:8983/fedora/rest/njaffer-dev/46/35/f8/50/4635f850-afe2-47b8-a787-3ff12916fecf> 
   a ldp:RDFSource , 
     ldp:Container , 
     <http://www.jcp.org/jcr/nt/1.0folder> , 
     <http://www.jcp.org/jcr/nt/1.0hierarchyNode> , 
     <http://www.jcp.org/jcr/nt/1.0base> , 
     <http://www.jcp.org/jcr/mix/1.0created> , 
     fedora:Container , 
     fedora:Resource , 
     fedora:Resource , 
     <http://www.jcp.org/jcr/mix/1.0created> , 
     <http://www.jcp.org/jcr/mix/1.0lastModified> , 
     <http://www.jcp.org/jcr/mix/1.0referenceable> ;
	ns008:accessTo <http://127.0.0.1:8983/fedora/rest/njaffer-dev/qb/98/mf/44/qb98mf449> ;
	fedora:lastModifiedBy "bypassAdmin"^^<http://www.w3.org/2001/XMLSchema#string> ;
	fedora:createdBy "bypassAdmin"^^<http://www.w3.org/2001/XMLSchema#string> ;
	fedora:primaryType "nt:folder"^^<http://www.w3.org/2001/XMLSchema#string> ;
	fedora:created "2015-10-28T17:04:42.741Z"^^<http://www.w3.org/2001/XMLSchema#dateTime> ;
	fedora:mixinTypes "fedora:Container"^^<http://www.w3.org/2001/XMLSchema#string> , "fedora:Resource"^^<http://www.w3.org/2001/XMLSchema#string> ;
	fedora:lastModified "2015-10-28T17:04:42.741Z"^^<http://www.w3.org/2001/XMLSchema#dateTime> ;
	ns008:mode ns008:Write ;
	ns001:hasModel "Hydra::AccessControls::Permission"^^<http://www.w3.org/2001/XMLSchema#string> ;
	ns008:agent <http://projecthydra.org/ns/auth/person#roger@umich.edu> ;
	fedora:writable "true"^^<http://www.w3.org/2001/XMLSchema#boolean> ;
	fedora:hasParent <http://127.0.0.1:8983/fedora/rest/njaffer-dev> .
```

tl;dr: 

- `accessTo` points to the collection/work
- `agent` defines either the user or the group governed by this permission
- `mode` defines the action being permitted

The Permissions document gets indexed in Solr as

```javascript
{
        "system_create_dtsi": "2015-10-28T17:04:42Z",
        "system_modified_dtsi": "2015-10-28T17:04:42Z",
        "active_fedora_model_ssi": "Hydra::AccessControls::Permission",
        "has_model_ssim": [
          "Hydra::AccessControls::Permission"
        ],
        "id": "4635f850-afe2-47b8-a787-3ff12916fecf",
        "object_profile_ssm": [
          "{\"id\":\"4635f850-afe2-47b8-a787-3ff12916fecf\",\"mode\":[{\"id\":\"http://www.w3.org/ns/auth/acl#Write\"}],\"agent\":[{\"id\":\"http://projecthydra.org/ns/auth/person#roger@umich.edu\"}],\"access_to_id\":\"qb98mf449\"}"
        ],
        "accessTo_ssim": [
          "qb98mf449"
        ],
        "_version_": 1516295299110273000,
        "timestamp": "2015-10-28T17:04:42.848Z",
        "score": 1
      }
```

And the collection/work also gets the aggregated version of this data incorporated into this Solr document:

```javascript
#...
"edit_access_person_ssim": [
          "roger@umich.edu"
        ],
#...
```

Given an object `obj`:

```ruby
# assign users who can edit this object; can this use User objects?
> obj.edit_users = [ 'harry@hogwarts.edu', 'hermione@hogwarts.edu' ]
> obj.save
> obj.permissions =>
[
 <Hydra::AccessControls::Permission id: 4635f850-afe2-47b8-a787-3ff12916fecf agent: "http://projecthydra.org/ns/auth/person#harry@hogwarts.edu" mode: "http://www.w3.org/ns/auth/acl#Write" access_to: "qb98mf449">, 
 <Hydra::AccessControls::Permission id: 7f96f26a-c4a2-4b5c-8ec0-183d6b3cb430 agent: "http://projecthydra.org/ns/auth/person#hermione@hogwarts.edu" mode: "http://www.w3.org/ns/auth/acl#Write" access_to: "qb98mf449">
]
```




