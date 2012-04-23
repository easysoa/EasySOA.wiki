This page is about technical solutions to provide seamless import/export of workflow files from/to EasySOA. The goals, extracted from [[EasySOA and workflow build process]], are the following:

* Architects should be able to work on workflow files (business, technical and executable files) stored on EasySOA as easily as if they were stored locally.
* Constraints:
  * shall be available when using "vanilla" (not EasySOA-branded) editors, at least in a "fallback", less user-friendly mode.
  * (optional) should provide an offline mode, while keeping the data's consistency -- avoiding to spread data on several storages.
  * (optional) should not require any change to the editors

## Issue #1: file transfer
<table>
<tr>
<th></th>
<th>Consistency</th>
<th>Offline mode</th>
<th>No changes to editor</th>
</tr>
<tr>
<th><a href="#issue1solution1">Solution #1</a></th>
<td>+</td>
<td>--</td>
<td>++</td>
</tr>
<th><a href="#issue1solution2">Solution #2</a></th>
<td>-</td>
<td>?</td>
<td>--</td>
</tr>
</table>

### <a name="issue1solution1" /> Solution #1: WebDAV mountpoint
#### Idea
"Mount" a remote Nuxeo "view" on the user's filesystem. Then, editors would work as usual, and users could browse this filesystem to import or export the files at relevant places.

As a variant, one could add wizards in editors to create the files in the right folder (based on the project name, workflow name, and so on).

#### Links
[WebDAV in Nuxeo](http://doc.nuxeo.com/display/NXDOC/WebDAV) and [Working with WebDAV in Nuxeo](http://doc.nuxeo.com/display/DMDOC/Working+with+WebDAV+and+WSS)

#### Example
Nuxeo view (might be completely different):

    .
    └── projects
        ├── proj1
        │   ├── service1
        │   ├── service2
        │   ├── workflow1
        │   │   ├── doc1
        │   │   └── doc2
        │   └── workflow2
        │       ├── doc1
        │       └── doc2
        └── proj2
            ├── service1
            └── service2

User's FS:

    .
    ├── my_docs
    ├── programs
    └── work

Nuxeo view mounted on user's FS:

    .
    ├── my_docs
    ├── programs
    └── work
        └── projects
            ├── proj1
            │   ├── service1
            │   ├── service2
            │   ├── workflow1
            │   │   ├── doc1
            │   │   └── doc2
            │   └── workflow2
            │       ├── doc1
            │       └── doc2
            └── proj2
                ├── service1
                └── service2

### <a name="issue1solution2" /> Solution #2: dedicated library
We could build a library performing file transfer with Nuxeo (import and export). This library would be integrated in editors (with some UI modifications) and would then enable users to use remote files.
For editors which can't be modified, Nuxeo's web interface would be used to upload or download files.

## Issue #2: offline mode
How could we provide a seamless experience to the user, be he offline or online?

### Solution #1: offline Nuxeo
We could put a local instance of Nuxeo on each designer's machine, and keep it in sync with the central instance when the network is on.

It doesn't seem feasible, since an [old version of Nuxeo's documentation](http://community.nuxeo.com/5.3/books/nuxeo-book/html/admin-synch.html) mentions it but in _read-only_ mode.
I (fenrhil) could not find a matching page in the [current documentation](http://doc.nuxeo.com/display/MAIN/Nuxeo+Documentation+Center+Home)), though. The closest matches were:
* a page about [Android sync](http://doc.nuxeo.com/display/NXDOC/Nuxeo+Android+Connector), which mentions "offline usage"
* a [page with an "offline client" section](http://doc.nuxeo.com/display/NXDOC53/Deployment+options), which, sadly, is empty

