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
- Ok, I see the VIRTUAL_ENV
- So if we were to have multiple stages in the pipeline, we would just have the 1 JetJob and the do something like multiple apply statements here:

`p.readFrom(source)`
         `.withoutTimestamps()`
         `.apply(mapUsingPython(new PythonServiceConfig()`
                 `.setBaseDir(skLearn)`
                 `.setHandlerModule("example_1_inference_jet")`
                 `.setHandlerFunction("handle")))`
                 `.setLocalParallelism(1)`
                 `.addTimestamps(x -> NANOSECONDS.toMillis(System.nanoTime()), 0)`
         `.window(sliding(SECONDS.toMillis(WIN_SIZE), SECONDS.toMillis(SLIDE_BY)))`
         `.aggregate(counting())`
         `.writeTo(Sinks.logger(wr -> String.format("%,d: %,.1f req/s",`
                 `MILLISECONDS.toSeconds(wr.end()),`
                 `(double) wr.result() / WIN_SIZE)`
       

Would be nice to have an example, though I'd imagine people familiar with jet would know already.

- If the above is true, i.e. you can add stages to the pipeline, and submit as a JetJob. Then does the server take care of resource management i.e. scheduling different stages on different nodes. I'd imagine that people familiar with Jet will know this.

- Demos: https://github.com/hazelcast/hazelcast-jet-demos

- Lol: 

"This is a code example, not trading advice. Do not use it to make investment decisions. Please!"
- JobConfig ... interesting.
JobConfig jobConfig = new JobConfig();
        jobConfig.setName("h2o Breast Cancer Classification");
        jobConfig.attachFile(modelFile.toString(), "model");

https://jet.hazelcast.org/demos/

- Does it look for requirements, init, cleanup, based on "PythonServiceConfig().setBaseDir(skLearn)". It would seem so. I suppose the JobConfig is nice if in the java env to supply files? There would be no equivalent in python? One would have to copy to a local folder or something in the init.sh?




