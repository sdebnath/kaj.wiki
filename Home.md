
**Kaj** [_kaahj_] language: _bengali_, noun: _a piece of work that has been given to someone : a job for someone to do_

Kaj is an Erlang framework to schedule, manage, and execute jobs reliably. It distinguishes itself from others in that it allows for durable, reliable, distributed job scheduling and execution. Kaj does not provide any real time guarantees and but instead offers enhanced resilience functionality to ensure that jobs do not get "lost" in the event of a system failure. Making it ideal for Erlang applications that have tasks that require to be executed after a certain period of time past an event or for recurring maintenance tasks with no hard deadlines.

Given the nature of distributed systems and the plethora of failure scenarios, Kaj may not be able to invoke a particular job at the intended execution time, but Kaj **guarantees** that the job will be executed _**at least once**_, sometime in the future. A particular job may be executed multiple times due to failures, so the onus is on the developer to write idempotent jobs, and if need be, transactional.


## Motivation

At Pryvy, we are using a 2 phase commit protocol to post media content. During the first phase, the client invokes 'begin' to initiate a request to post metadata and the server responds with a staging post and URLs for the client to use to upload the media. Client follows that by uploading the content to the designated URLs and then invoking 'done' to signal the server to finish processing and making the media available to the public. In case of failure after phase 1, there is no guarantee that the client uploaded any or all the media content or that the client was able to invoke 'done' after it finished uploading. 

To guard against long term storage of incomplete media post requests, we wanted to garbage collect the staged media post metadata and any content that was uploaded after a certain timeout period. Our main requirement was that we execute the garbage collector for that specific item at least once. The job itself was idempotent, i.e., check if staged entry exists, if so, delete entry and associated media if any. And if staged entry, does not exist, assume it was successfully made public in which case return ok. So multiple garbage collection attempts on the same key was not an issue.

## Future Todos
* Integrate with esl/jobs to regulate task loads