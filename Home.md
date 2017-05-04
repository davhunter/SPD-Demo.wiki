The **SPD-demo** project is a sample MuleSoft Anypoint application that reads in a couple of different types of files (pipe-delimited), and uses the contents to populate a MySQL database. It's written for sample purposes only, for use by SPD developers.

# Flows
There are a few flows in the code, not all of which are used at any one time:

* Postal Code Flows:
    * `process_postal_codes`: The main flow for processing postal codes. Reads in the file, converts it to "records," then passes control off to a VM queue for processing.
    * `splitPCRecordsFlow`: Used to split the list of records into a multi-threaded model, and passes each "thread" off to another VM
    * `processPostalCodeRecordFlow`: Accepts a postal code record, calls a MySQL Stored proc to upsert it into the database, and then collects all records back together, before passing flow control back to the `process_postal_codes` flow.
* Access Key Flows:
    * `process_access_keys_async`, `splitAccessKeysFlow`, and `processAccessKeyRecords': Same as the flows for processing postal codes, except that access keys are being processed, and instead of calling a stored procedure to "upsert" the data, the DB table is truncated and then each record is inserted.
    * `process_accesskeys-ondemand`: Subflow (not a flow) which can be used to process access keys serially, after postal codes are processed. This would be used if a dependency is required; if the application were required to process postal codes, and then process access keys. A Flow Ref would need to be added to `process_postal_codes' to call this subflow, and the `process_access_keys_async` flow would need to be disabled. Because MuleSoft doesn't support reading a file on-demand, the File connector could not be used for this flow, so Java code was used instead.

# Java Code
As mentioned above, Java Transformers were created to retrieve a list of files (based on regex), load a file, and move/archive a file. The Java code is only used for reading access key files, but was written to be generic, such that it could be used for any other files.

## Canonical Data Model
No CDM was created for this sample code; "fields" are simply broken up into an array of strings in the payload, and processed that way. Not the best way to do it, but it was the quickest, for demo purposes.