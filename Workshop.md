## Workshop: Introduction to data processing with [Apache Flink](https://flink.apache.org/)

### If you want to follow along and build this project, please complete the 'Dev setup' and 'Running the project - Option 1' steps.  
  
The slides will be up a few days after BC Hacks is complete.  

# Setup

## Requirements
* Java 8 SDK
* Git
* Gradle
* Code editor of choice

## Dev setup
1. Clone this repo  
``` git clone https://github.com/Cisco-AMP/sectweet.git ``` 
2. Check out the workshop version  
``` git checkout tags/v0.1.workshop ```  
3. Build  
``` ./gradlew clean build ```
4. All tests should pass  
``` ./gradlew test ```

## Running the project
**Option 1**: use our test files in the data/ directory 
  
1. Unpack the file  
``` gunzip data/tweets20191215-20201111.out.gz ```  
2. Run the Flink job in embedded mode as follows:  
``` ./gradlew run --args="--file-source data/tweets20191215-20201111.out.gz"```

**Option 2**: use your own twitter account  
  
Prerequisites:  
You need apply for a Twitter developer account to be able to call their APIs:   
https://developer.twitter.com/en/apply-for-access  
You will also need to generate a new key for your app:   
https://developer.twitter.com/en/docs/basics/apps/overview  
  
1. Run the Flink job in embedded mode as follows:  
``` ./gradlew run --args="--twitter-source.consumerKey <key> --twitter-source.consumerSecret <secret> twitter-source.token <token> --twitter-source.tokenSecret <tokenSecret>"```

## IntelliJ setup (Optional)
1. Import Project
2. Select the build.gradle file
3. Select "Use Gradle 'wrapper' task configuration"
4. Hit OK and IntelliJ will start downloading dependencies

## Troubleshooting
1. java.time.format.DateTimeParseException during runs  
Do you have multiple versions of Java installed?  
If so, add specify where the Java 8 home directory is during build steps, i.e.
```./gradlew -Dorg.gradle.java.home=(java home dir) clean run --args="--file-source <testFile>"```


## Additional Readings
https://www.oreilly.com/ideas/the-world-beyond-batch-streaming-101  
https://www.oreilly.com/ideas/the-world-beyond-batch-streaming-102