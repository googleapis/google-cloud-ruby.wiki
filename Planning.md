# Planning

This page is the home for improvements to this project that do not belong in the [Feature backlog](Feature-backlog).

## Documentation

There is a strong consensus to move the gh-pages documentation to a community-standard format with a GCP theme. The most likely format is the default output of YARD. See [google-cloud-ruby on rubydoc.info](http://www.rubydoc.info/github/GoogleCloudPlatform/google-cloud-ruby) for a non-customized, default example. This format can be customized with GCP branding, and we have branding assets (CSS, etc) that we used for the documentation prior to the Angular site app.

The new format needs to resolve the following cleanup issues, which were closed on 2018-3-6 (but not fixed) due to delays in moving to a new format:

* [Links to source code of methods on protobuf types are broken](https://github.com/GoogleCloudPlatform/google-cloud-ruby/issues/1423)
* [Full YARD parameter type is not displayed in documentation](https://github.com/GoogleCloudPlatform/google-cloud-ruby/issues/1422)
* [Links to library methods not resolved in guides](https://github.com/GoogleCloudPlatform/google-cloud-ruby/issues/1370)
* [gh-pages "umbrella" package nav not active when Protobuf type is viewed](https://github.com/GoogleCloudPlatform/google-cloud-ruby/issues/1258)
* ['Data Types' nav item not active when GAPIC type is viewed](https://github.com/GoogleCloudPlatform/google-cloud-ruby/issues/1252)
* Positional vs. named arguments
* Yield param types do not link
* [Add Search](https://github.com/GoogleCloudPlatform/google-cloud-common/issues/86)
* [Add API Reference](https://github.com/GoogleCloudPlatform/google-cloud-common/issues/85)
* [Add inheritance to Code Constucts JSON](https://github.com/GoogleCloudPlatform/google-cloud-common/issues/84)
* [Add namespace navigation to Code Constucts JSON](https://github.com/GoogleCloudPlatform/google-cloud-common/issues/83)
* [Add type to Code Constructs JSON](https://github.com/GoogleCloudPlatform/google-cloud-common/issues/81)
* [Add Method Groups](https://github.com/GoogleCloudPlatform/google-cloud-common/issues/80)
* [Add line numbers to longer code examples](https://github.com/GoogleCloudPlatform/google-cloud-common/issues/121)