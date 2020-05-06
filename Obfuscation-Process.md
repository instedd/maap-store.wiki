# Overview

# Patient Identification Numbers (PID)

Lab Record Imports may include a special "Patient ID" column, that indicates
which is the patient associated with a particular lab record.
These associations between patient IDs and lab records are extremely sensitive
data, and they can't remain accessible server side.

For this reason, after each Lab Record Import
PIDs are submitted to a hashing process that comprises the following steps:

1. Hash each plain PID 
2. Add an entry in PatientIdHashes table, to keep register of which patient is
associated with each hash
2. Modify the uploaded file, replacing each value on the PID column with
its hashed version and save the file

This hashing process occurs every ~10 minutes through the execution of
a Sidekiq cron job.