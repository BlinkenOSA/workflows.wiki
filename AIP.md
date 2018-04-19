## What is an AIP?
### Packaging can help with the storage and arrangement of the related files of an archival object.
***
The processing of archival content can create logs, derivatives, depictions, and metadata. The whole of the AIP is distributed and stored in  several places. Most digital content is stored within a package containing preservation and access copies along with related submission documentation, administrative metadata and checksums. The descriptive metadata is then put into a database record. This separation reduces the need to update the package as further descriptive information is found or added as it is substantially easier to update a database as it is to update a package (especially when it is stored upon multiple LTO tapes).

Here is a conceptual draft AIP package structure:

<ul>
  <li>Package-Named-After-ID/</li>
  <ul>
    <li>Content/</li>
    <ul>
      <li>Preservation/</li>
      <ul>
        <li>preservation_masterfile</li>
      </ul>
      <li>Access/</li>
      <ul>
        <li>accesscopy_file</li>
      </ul>
    </ul>
    <li>Metadata/</li>
    <ul>
      <li>Preservation/</li>
      <ul>
        <li>preservation_masterfile_checksum</li>
        <li>technical_metadata_from_preservation_masterfile</li>
      </ul>
      <li>Access/</li>
      <ul>
        <li>accesscopy_file_checksum</li>
      </ul>
    </ul>
  </ul>
</ul>