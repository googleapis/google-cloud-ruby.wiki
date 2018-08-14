YARD creates directories and files that are case-sensitive. This can be a problem for gems that have namespaces that vary only by case. e.g. `Google::Cloud::VideoIntelligence` and `Google::Cloud::Videointelligence`. Some platforms, such as OS X, have file systems that are case-insensitive by default. If you are wanting to contribute to the documentation but on OS X you can do the following:

### Create a case-sensitive volume

Open Disk Utility and click on the "Partition" button.

![fs-case-0](https://user-images.githubusercontent.com/730/44111223-1ac2dbb2-9fbf-11e8-8355-265f9da630c9.png)

If you are using APFS choose "Add Volume".

![fs-case-1](https://user-images.githubusercontent.com/730/44111238-234c135c-9fbf-11e8-87d3-53a830a6b4a6.png)

Give the new volume a name and choose "APFS (Case-sensitive)" or "APFS (Case-sensitive, Encrypted)" for the volum's format.

![fs-case-2](https://user-images.githubusercontent.com/730/44111247-2a92bbb6-9fbf-11e8-8689-e8ab1eca6eb4.png)

Now you have a volume that is case-sensitive. We will use this volume to be the target for all the documentation changes.

![fs-case-3](https://user-images.githubusercontent.com/730/44111255-3017ca54-9fbf-11e8-8e0d-7fc86e0b010f.png)

### Configure google-cloud-ruby to use the case-sensitive volume

By setting the `GCLOUD_TMP_DIR` environment variable we can override the system's default tmp directory used for generating documentation.

```
$ export GCLOUD_TMP_DIR=/Volumes/development/tmp
```
