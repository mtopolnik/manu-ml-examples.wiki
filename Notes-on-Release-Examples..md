## From Marko

there are three directories: hazelcast-jet, jet-job and python

python contains your work, sklearn

also a function I added to integrate with jet, example_1_inference_jet.py

this is something to review, how this intergation is supposed to work

in hazelcast-jet there's a bin directory, you can start jet from there with jet-start

there's also the jet command there

you use jet submit <jarfile> to submit a job to Jet

and the job is in jet-job

it has to be compiled with Maven, mvn package (edited) 

and then jet submit target/jet-job-1.0-SNAPSHOT-jar-with-dependencies.jar (edited) 

the expected behavior is that you can see some output in the Jet server log

`2020-01-28 10:10:01,195  INFO [loggerSink#0] [hz.elastic_burnell.jet.blocking.thread-1] - [192.168.1.4]:5701 [jet] [4.0-SNAPSHOT] 343,544: 415.7 req/s`

## Thoughts / Notes

- Looks like it is installing requirements.txt if it finds it in the directory with the python handler. Correct?
- I didn't see it setting up a virtual env but when I re-run without requirements.txt it fails so my guess is that it is setting up a new env.
- Tested, removing the requriements.txt file is fine.
- Looks like there is a init.sh that currently doesn't do anything. Similarly there is a cleanup.sh.



