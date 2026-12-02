<br>

<a name="partner-transcriptioninfo-api"></a>

## Partner: TranscriptionInfo API

| Endpoint | Method | Description |
|-----|-----|-----|
| [/api/v0/partnerRpc/transcriptionInfo.fetchPendingJobs](#fetch-pending-jobs) | jsonRpc | Fetch pending jobs |
| [/api/v0/partnerRpc/transcriptionInfo.completeJob](#complete-job) | jsonRpc | Complete job |
| [/api/v0/partnerRpc/transcriptionInfo.getJobsStats](#get-jobs-stats) | jsonRpc | Get jobs stats |
| [/api/v0/partnerRpc/transcriptionInfo.getTranscriptionUrl](#get-transcription-url) | jsonRpc | Get transcription url |
| [/api/v0/partnerRpc/transcriptionInfo.postSummary](#post-summary) | jsonRpc | Post summary |

<br>

<a name="fetch-pending-jobs"></a>

### Fetch pending jobs

**Method:** jsonRpc

**HTTP Method:** POST

**Path:** /api/v0/partnerRpc/transcriptionInfo.fetchPendingJobs

**Description:** API returns pending transcription postprocessing jobs, one per finished videochat transcript. A job that isn't processed within 24 hours after the transcript was posted is dead-lettered (a job leased before that is not interrupted). Each returned job is leased - call transcriptionInfo.postSummary (or transcriptionInfo.completeJob on failure) to report the outcome, or it becomes fetchable again once the lease expires.

**Request:** 

<pre>
{
    "limit": int <span color="#1b1ef7"> // max number of jobs to return (1-100)</span>
}
</pre>

**Response:** 

<pre>
{
    "data": {
        "jobs": [{
            "jobId": string
            "payload": {
                "resourceId": string <span color="#1b1ef7"> // id of the transcript resource (plain text file)</span>
                "networkId": string
                "channelSource": string <span color="#1b1ef7"> // textchat the transcript was posted to, the summary is posted there too</span>
                "videochatId": string
                "title": string <span color="#1b1ef7"> // transcript title</span>
                "createdAt": int <span color="#1b1ef7"> // transcription start time, unix seconds</span>
            }
            "attemptCount": int <span color="#1b1ef7"> // how many times this job has been leased so far, including this time</span>
        }]
    }
    "error": { "status": bool, "code": int, "message": string }
}
</pre>

<br>

<a name="complete-job"></a>

### Complete job

**Method:** jsonRpc

**HTTP Method:** POST

**Path:** /api/v0/partnerRpc/transcriptionInfo.completeJob

**Description:** API reports the outcome of a transcription postprocessing job: success completes it, failure either requeues it for retry or dead-letters it once attempts are exhausted. Idempotent - completing an already-terminal job again is a no-op, not an error. Not needed after transcriptionInfo.postSummary, which completes the job itself.

**Request:** 

<pre>
{
    "jobId": string
    "success": bool
    "error": string <span color="#1b1ef7"> // error message when success is false</span>
}
</pre>

**Response:** 

<pre>
{
    "error": { "status": bool, "code": int, "message": string }
}
</pre>

<br>

<a name="get-jobs-stats"></a>

### Get jobs stats

**Method:** jsonRpc

**HTTP Method:** POST

**Path:** /api/v0/partnerRpc/transcriptionInfo.getJobsStats

**Description:** API returns the current transcription postprocessing backlog size (pending + leased job counts) and the createdAt of its oldest job, for monitoring. Does not include historical completed/dead job totals.

**Request:** 

<pre>
</pre>

**Response:** 

<pre>
{
    "data": {
        "pendingCount": int
        "leasedCount": int
        "oldestPendingCreatedAt": timestamp
    }
    "error": { "status": bool, "code": int, "message": string }
}
</pre>

<br>

<a name="get-transcription-url"></a>

### Get transcription url

**Method:** jsonRpc

**HTTP Method:** POST

**Path:** /api/v0/partnerRpc/transcriptionInfo.getTranscriptionUrl

**Description:** API returns direct URL to the transcript text file of a transcription postprocessing job. Transcripts are addressed by job only, so this scope can't be used to read arbitrary resources.

**Request:** 

<pre>
{
    "jobId": string
}
</pre>

**Response:** 

<pre>
{
    "data": {
        "url": string
        "encryptionVersion": string <span color="#1b1ef7"> // encryption version, like 'verus.v1'</span>
        "encryptionEpoch": int <span color="#1b1ef7"> // epoch defines key bundle that was used for encryption</span>
        "encryptionEpk": string <span color="#1b1ef7"> // ephemeral public key that should be used to decrypt cypher data</span>
    }
    "error": { "status": bool, "code": int, "message": string }
}
</pre>

<br>

<a name="post-summary"></a>

### Post summary

**Method:** jsonRpc

**HTTP Method:** POST

**Path:** /api/v0/partnerRpc/transcriptionInfo.postSummary

**Description:** API uploads the transcript summary as a markdown file (up to 2MB) and posts it as an attachment of a system message (eventType "transcriptionSummary") into the same textchat as the transcript, then completes the job. Idempotent - posting a summary for an already completed job is a no-op, so a retried call never posts the summary twice.

**Request:** 

<pre>
{
    "jobId": string
    "summary": string <span color="#1b1ef7"> // summary text (markdown), up to 2MB; posted to the textchat as a .md file</span>
}
</pre>

**Response:** 

<pre>
{
    "error": { "status": bool, "code": int, "message": string }
}
</pre>

