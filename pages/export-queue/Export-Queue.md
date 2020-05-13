The Export Queue is a more passive component in the architecture of the Factorio Item Browser, as it does not do 
anything on its own. Its task is to provide a queue for the export jobs to be executed on the Exporter.

**API specification: https://docs.factorio-item-browser.com/export-queue**

## System architecture

[[/asset/image/export-queue/system-architecture.png|System architecture]]

There are three components which are accessing and changing the data in the Export Queue:

- **API:** The API will add new export jobs to the queue whenever it is needed. The API is the only source of new 
  export jobs, no other component will create any. Additionally, the API will check the status of the export jobs to
  provide it to the Portal API and thus the Portal Frontend.
   
- **Export:** The Export will look for any jobs with the status `queued`, and will process them one after another. It 
  will update the status several times to signal the process of the export job, eventually setting it to `uploaded`
  when finished.
  
- **API Import:** The API Import will look for any jobs with the status `uploaded`, signaling that the data has been
  in fact uploaded to the FTP space. It will import the data of these jobs into the database of the API, updating the
  job status to eventually read `done`. 

## Life-cycle of export jobs

[[/asset/image/export-queue/state-diagram.png|State diagram]]

The diagram shows the possible state changes of the export jobs, including which component is using the states.

- **queued:** The export job has been newly created, and is currently queued for further processing. The Export is 
  looking for this status to get new jobs.
  
- **downloading:** The Export is currently downloading the required mods from the Factorio Mod Portal to process the 
  export job.
  
- **processing:** The Export is currently processing the job by launching the Factorio game and parsing the received
  data. This also includes rendering all the icons.

- **uploading:** The Export finished gathering the data, and is currently uploading it to the FTP space.

- **uploaded:** The Export finished uploading the data, and thus completed its part on the export job. The API Import is
  looking for this status to further process the jobs.
  
- **importing:** The API Import is currently writing all the data to the API database.

- **done:** The export job has been fully processed, and its data is available for the Portal Frontend to be displayed.
  This state is final and cannot be altered further through the API.

- **error:** An error occurred in any of the other states, and further processing is not possible. The export job will
  contain an error message describing what happened. This state is final and cannot be altered further through the API.
