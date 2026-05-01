# cocina-editor

The Stanford Digital Repository uses JSON metadata to describe "items" in the
repository. The metadata schema is documented in the [cocina-models] repository.
This repository includes an OpenAPI schema that we primarily use for
documentation and validation purposes.

Currently we are asking curators to edit item descriptions using uploaded CSV files, with
thousands of columns, which map to parts of the JSON structure. This works well for bulk
edits that need to touch many items in the repository. But we would like to
also have a browser based editor we can integrate into [argo-b3] which is a new web interface we
are developing for the SDR.

The JSON metadata is complex, and there are different types of items in the
repository. However our initial MVP for the editor is focused soley on the
descriptive metadata which can be found in the top level description property of
the Cocina JSON.

A set of files has been provided in the samples directory, where
each filename is named after the type. In addition you can find a web
presentation of the item. Ideally the editing interface would look similar, or
expose similar properties as the public web presentation.

Here is a list of the sample items and their public URLs:

- 3d.json: https://purl.stanford.edu/bb648mk7250
- book.json: https://purl.stanford.edu/bb000qq8509
- document: https://purl.stanford.edu/bb012vn3798
- file: jhttps://purl.stanford.edu/bb184mv6571
- geo: https://purl.stanford.edu/bb058zh0946
- image: https://purl.stanford.edu/bb000kg4251
- map: https://purl.stanford.edu/bb023fw1977
- media-audio.json - https://purl.stanford.edu/bb034wm3873
- media-video.json - https://purl.stanford.edu/bb012xz4244
- web-archive.json https://purl.stanford.edu/bb964fx5267

The editor could run client side in the browser. But if you think of another way
of building this functionality so that it fits better into the argo-b3
application, that would be helpful.

I've made some repository clones available in this directory:

- [argo-b3]: the web app that will incorporate the new editor
- [cocina-models]: the repository that contains the OpenAPI schema for Cocina,
  and additional documentation, and Ruby classes for working with it.
- [dor-services-client]: argo-b3 uses the dor-services-client gem to persist the Cocina metadata.
- [cocina_display]: a newish gem for displaying parts of the Cocina metadata

Please propopse a design and plan for implementing the editor.

[cocina-models]: https://github.com/sul-dlss/cocina-models
[argo-b3]: https://github.com/sul-dlss/argo-b3
