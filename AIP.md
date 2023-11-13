## What is an AIP?
### Packaging can help with storing and arranging the related files of an archival object.
***
The archival content processing can result in the creation of logs, reports, derivatives, and metadata. The digital content is stored in an AIP package that includes preservation and access copies, administrative metadata, and checksums. The descriptive metadata is added to a corresponding AMS database entry.

Here is the AIP package structure:

<ul>
  <li>Package Named After barcode: HU_OSA_[0-9]{8}</li>
  <ul>
    <li>Content/</li>
    <ul>
      <li>Preservation/</li>
      <ul>
        <li>Preservation master file</li>
      </ul>
      <li>Access/</li>
      <ul>
        <li>Accesscopy file</li>
      </ul>
    </ul>
    <li>Metadata/</li>
    <ul>
      <li>Preservation/</li>
      <ul>
        <li>Preservation master file checksum</li>
        <li>Technical metadata from the preservation master file</li>
        <li>Descriptive metadata from AMS</li>
      </ul>
    </ul>
  </ul>
</ul>