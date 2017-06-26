Overview of SDR Rough Notes
---------------------------

- ETDs, Hydrus: Two oldest hydra heads we have. ETDs is super brittle. 
- Process POV: 
    - Give user a space to prepare an object.
    - Call out to SURI, create object.
    - ETD: custom-coded probably for DOR services gem
    - Hydrus: calls out to dor-services… app?
    - They hold copies of materials in apps and in DOR.
    - workflows for each that do some stuff to pre-assembly.
    - Stub out records. Put in order (ETDs is diff order), Hydrus.

ETDs can’t be edited after registrar signs off on it. Can be edited in Argo with permissions.

Hydrus: can edit in either side, albeit dor-side editing can break things in hydrus app.

Adding in cat-keys for linking to catalog records adds on the dor-side, doesn’t occur in Hydrus right now. Hydrus set up to be really faculty focused. 

Wowza streaming service is used for A/V stuff.

ETDs has a mediation process (registrar, faculty members sign off). Scripts in code mix signature sheets into a master PDF into ETD itself, gathers supplemental files in the record (though they are in diff places in DOR).

Hydrus can have a mediation process. when setting up a collection, can set up a review process. primarily metadata focus. Validate on XML, not schema-validation. Laura could help with this. 

the xml validation happens in common accessioning. 

other ways stuff get in:
- DPG: digital production group, imaging lab in Green. Tied into Goobi. Pre-assembly steps. Stub out content metadata. Organize content into logical order. Pass off to common accessioning. Puts into a lyber-services-prod. there is assembly directory under dor mount. Put under pair tree based on druid. Does not have a manifest as long as it is in a druid named directory and has a workflow. 
- Scripts for batch generation of druids generally happens with Ben, Laura. Bulk of stuff goes through pre-assembly.
- Either Accessioning team (including Peter with Revs), WAS, GIS
- GIS workflow
    - Atlases go through Ben & Laura.
    - Complication with workflow is the metadata piece.
    - Argo basically becomes the admin interface. 

Once metadata unit took over managing metadata, took over hurdles.

Keep adovcating for additional accessioning tools in Argo. 
- train up staff around library to know how to hit targets for passing to pre-assembly
- tools: 1 to do a pre-flight check on assembled content; 2 to kick off the pre-assembly process.
    - then can labs handle their own content, spec coll.
    - content management tools. spec out in tickets.
- problem with a separate app instead of integrating into Argo: 
    - Jeff can prep content. Put only way to kick off process is library access on lyber-prod. Limited access because can cause issues for SDR.
    - Having those based in Argo would make the sense. 
    - Batch ness is what is going on with that. 

SDR3: service-oriented, pre-assembly, doesn’t worry about back. Pre-assembly needs to be torn apart. Preservation-core doesn’t have anyone who knows it well.
- Filling up disks so quickly now. Cam + Ben have workflow . 12 pres core disks right now, each around 50 TB. Eating up spinning disks. 
- Big effort underway to get pres-core under control. Julian has ideas about storage long term (cloud?) but growth of spinning disk.
- bagit bags sitting under druid tree for disks. Bagit used for export from dor workspace. Robot bags it up. Exports. Transferred across fire wall to whatever zone pres core is in. Bag get received on import directory. Moved over to DRUID tree. Then everything get cleans up

Indexing code. Chris & GeoDarren led sprint last year to get messaging queues going, but fragile. Will go down without notice. Daily network outages for queue. Pick chris’s brain about the indexing queue / messaging works. 

ETDs. Cathy has Content Model. Tony is person for code. 

Logging & monitoring for indexing code. 

Spotlight. SearchWorks & Purl is pretty stable.

Spotlight will eventually have same fields/indexing as SW + Purl.

Spotlight mostly but doesn’t always DOR. 

Databases: want the ability to expose citation indexes. Solution for this. Cantor Metadata Records: have their own content management system. Want to expose their records as MODS in searchworks. But no mechanism for taking in 3rd party MODS records. Get the dump. Laney was managing, go check her notes in Consul. How to tie into an updateable database of record for mods records. 

Laura & Arcadia 1-1 relationship between Hydrus APOs and Collections. Working hard to minimize APOs that are out there. Working with units . Unhappy with APO structure now - rights metadata should be dumped entirely. A la carte approach to rights metadata. Can pick + choose between options available.

IIIF publication is owned by Purl (done on the fly there for the manifests). Dual support for IIIIF Pres API 2.x, 3.x. Moving ahead starting on June 5-6. Chris has owned that code. dor-services gem has the logic for building the manifests. Used to include in publish step of workflow. Some good reasons for caching a doc that way. 

Mirador instances locally: mirador at stanford app spun up. Nicole, Stu, Drew, John, Vanessa… what would a mirador service at stanford look like? User management? Collections & annotations? mirador.stanford.edu 

Mirador is a configurable option in spotlight as the primary viewer. Supporting vatican use cases. Comparison with annotations. 

IIIF badge is on all purl + embed objects for drag + drop. UV will be primary viewer in access environments. 

Expanded amount of DC that goes into manifests in a sprint a month or so ago. All poitns to MODS service so can pullin more complex data if you want to. 

5 robots machines. deploy assembly + accessioning on. All are good. Could push through a lot more content there.

Starting to look at bigger accessioning jobs. Can deploy multiple robots on multiple machines. 

Indexing for SDR Rough Notes
----------------------------

SDR indexing:

Release Tag in Argo
Robot sees that and publishes to PURL
Checkout "releaseData" here: https://purl.stanford.edu/dx799rr1936.xm
Service (?) trolling PURL filesystem to look for new things
Add this to API application called ‘purl-fetcher’
That same example hree: https://purl-fetcher.stanford.edu/purls/druid:dx799rr1936
API application has changes endpoint that takes some params that show the latest changes since x time: https://purl-fetcher.stanford.edu/docs/changes 
Docs for the API here: https://github.com/sul-dlss/purl-fetcher 
Then “DiscoveryDispatcher" queries purl-fetcher and "dispatches" index calls to "sw-indexer". 
These dispatches basically say "index this, delete that"
Then the sw-indexer does that indexing work
No idea if this is current though: https://consul.stanford.edu/display/GRYPHONDOR/SDR+Discovery+Release+Management

Doesn’t include: 
- release tag generation in Argo
- PURL info
- Which robots publish to purl (common-accessioning?)
- SW thumbnails management (where does embed call for files?)


Hydrus:

Hydrus -- better known as SDR Online Deposit
- GUI: http://sdr.stanford.edu
- Code: https://github.com/sul-dlss/hydrus
- Machine: ?
- Users: ? (Auth used with devise)

User:
- Creates a Collection, Object, other…
    - Requirements, profile, etc. is a mess
- dor-services gem
    - Hydrus:GenericObject.register_dor_object()
    - Dor::RegistrationService.register_object(params)
    - https://github.com/sul-dlss/dor-services/blob/master/lib/dor/services/registration_service.rb#L48
        - Required param: :object_type, :label
        - Optional param: metadata_source
        - source_id     = params[:source_id] || {}
        - other_ids     = params[:other_ids] || {}
        - tags          = params[:tags] || []
        - collection    = params[:collection]
        - APO object
        - Builds metadata
        - Sets workflow priority
        - Creates ‘seed’ data stream for each object
        - Initiates workflow (passed with)
        - Asserts content model in fedora
        - Adds relationship to parent in fedora
        - Saves
    - Looks up PID
    - Removes coll.remove_relationship :has_model, 'info:fedora/afmodel:Dor_Collection' in fedora
    - Asserts fedora coll.assert_content_model to Hydrus-specific
    - Sets type
    - Creates Hydrus event
    - :object_type       => obj_typ,
    -       :admin_policy      => apo_pid,
    -       :source_id         => { proj => "#{obj_typ}-#{user_string}-#{tm}" },
    -       :label             => proj,
    -       :tags              => ["Project : #{proj}"],
    -       :initiate_workflow => [Dor::Config.hydrus.app_workflow],
    - Is this the workflow? https://github.com/sul-dlss/hydrus/blob/master/config/assemblyWF_hydrus.xml
        - <?xml version="1.0"?>
	<workflow>
	  <process name="start-assembly"        priority="80" status="completed" lifecycle="pipelined"/>
	  <process name="jp2-create"            priority="80" status="skipped"/>
	  <process name="checksum-compute"      priority="80" status="waiting"/>
	  <process name="exif-collect"          priority="80" status="waiting"/>
	  <process name="accessioning-initiate" priority="80" status="waiting"/>
	</workflow>
    - 
