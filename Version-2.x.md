Reverse engineered the product while keeping most of original archtecture and optimised most visible bottlenecks:
* moved away from java decoding of mp3 to ffmpeg
* played with and then replaced faac with ffmpep
* removed all 3rd party java libraries dealing with medias