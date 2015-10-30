## Rails Front-End Basics
### Assets and Asset Pipeline
### Routes
### Controllers, Views, Layouts
### Partials and Helpers in Views

## Customizing Curation Concerns / Blacklight UI
Curation Concerns bases its UI off of the default Blacklight UI. As such, all the Curation Concern customizations of the Blacklight UI elements are stored within `./app/views/` and the UI elements created specifically to Curation Concerns are stored within `./app/views/curations_concerns`. Blacklight specific UI elements are stored within `blacklight/app/views`.

To override any of these views, you must create a file with the same name and relative path in your application. For example, if you want to override `app/views/curation_concerns/base/_attributes.html.erb` you would create `app/views/curation_concerns/base/_attributes.html.erb` in your local application. The easiest way to do this is to copy the existing view in your application and modify it from there.

## Identifying What View to Edit
Identifying which view is responsible for which piece of HTML can be difficult, given the rails way to have several levels of references. There are a couple methods I found useful:

1. When running the rails server from your console, load the page you want to modify and see what files from the app/views/ directories load. This will give you a list of the partials used on the page to investigate.

2. Load the page into your browser and use Chrome developer tools or Firefox's Firebug to identify a unique HTML element on the page. For example, 

## What's in the Views?
The following section unpacks each directory within the default curation_conceners/app/views/ directory

### app/views/catalog
### app/views/collections
### app/views/curation_concerns
`base/_attributes.html.rb`
includes attribute_rows
attribute_to_html
spec/renderers/curation_concerns/attribute_renderer_spec.rb
which use renderers and rspec to verify an expected output
presenters/curation_concerns/presents_attributes.rb
presents the attributes as an html table through the PresentsAttributes module
as defined in the AttributeRenderer class
### app/views/embargoes
### app/views/error
### app/views/layouts
### app/views/leases
### app/views/records/
### app/views/shared/
### app/views/upload_sets
### app/views/welcome
