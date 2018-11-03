# Welcome to Eluvio for Cal Hacks 5.0

Eluvio is a Berkeley-based software start-up building new technology to make today's Internet "content centric". Our decentralized software platform, the Eluvio Content Fabric, allows creators of digital content, viewers, infrastructure providers, and application developers to come together and enjoy a fast, low latency infrastructure for distributing, personalizing, selling, and consuming digital content.  

To realize the Content Fabric we are innovating several new foundational technologies for high performance, machine learning-driven content routing; programmable, just-in-time media delivery; trustless content protection, and scalable smart contracts for multi-party transactions.  

In this Hackathon we would like to challenge participants to create applications of the content fabric APIs, and to help us in expanding the machine learning capabilities around digital content in the platform.

## Table of contents

- [CalHacks Challenge Opportunities!](#CalHacks-Challenge-Opportunities)
    - [Challenge Option 1 - Eluvio Content Fabric API Challenge](#Challenge-Option-1---Eluvio-Content-Fabric-API-Challenge)
        - [Specific APIs](#Specific-APIs)
        - [Evalution Criteria](#Evalution-Criteria)
        - [Example Code and Slack Channel](#Example-Code-and-Slack-Channel)    
    - [Challenge Option 2 - Eluvio Machine Learning Challenge - Audio Tagging](#Challenge-Option-2---Eluvio-Machine-Learning-Challenge---Audio-Tagging)
        - [Dataset and Baseline Solution](#Dataset)
        - [Evaluation Metrics](#Evaluation-Metrics)
        - [Submission File](#Submission-File)
        - [Special Requirement](#Special-Requirement)
 - [Special Requirement](#Special-Requirement)
 - [Prizes](#Prizes)
    
## CalHacks Challenge Opportunities!

CalHacks participants may choose among two possible P\projects detailed below. The Eluvio team will choose the 3 top solutions in each category, with [prizes](#prizes) as described.  The API details, sample code, and the data sets for the machine learning problem are included in our public repo and highlighted below.  The slides from our CalHacks API Challenge presentation are available [here](https://github.com/eluv-io/calhacks/blob/master/ELUVIO%20%40%20CALHACKS%202018.pdf).

We will also be running a slack channel for Hackathon participants to ask questions and several of us will be present at the Hackathon event.

To join the Slack Channel, email calhacks@eluv.io

Slack channel: calhackseluvio.slack.com

Good luck and Happy Hacking!!

### What Can You Build with the Eluvio APIs? 
Many possible apps, but a few ideas include:
##### Distribute (stream, download) digital content from source without pre-transcoding/pre-packaging of outputs, low cost, fast
##### Create personalized outputs for each user, or device smart TVs, mobile or desktop applications from one source through programmable bitcode 
##### Tag/classify the media (for anything!), including with ML
##### Create marketplaces of content, user engagement and sponsorship using the smart contracts, metadata, and blockchain security built in
##### Allow users to transparently, securely share their data in exchange for their attention
##### Prove the integrity and version history of media served 


### Challenge Option 1 - Eluvio Content Fabric API Challenge

The content fabric APIs give application developers access to a scalable, decentralized system for storing and distributing digital content; fast, just-in-time streaming of video; a programmable bitcode pipeline (using LLVM/WASM) for customizing the media, and an embedded blockchain ledger mediating all access operations on content (create, modify, view) and providing "trustless" protection of the content in the fabric. The fabric APIs also allow for verification proofs of the integrity of content versions, and through built-in smart contracts, make possible value exchanges between user groups (content creators, sponsors, viewers) when content is created or consumed. 

### Getting Started with the APIs
Please read: https://github.com/eluv-io/calhacks/wiki/API-Quick-Start-for-the-Content-Fabric-APIs 

#### Specific APIs
* Create, Update, and Access/View content objects in the fabric via the main [Content Fabric REST API](http://eluv.io/api)
* Set content value on Creation, and implement custom hooks in Access Request, and Finalize operations via [Blockchain Smart Contract APIs](https://github.com/eluv-io/elv-client-js) (solidity source, JavaScript and native Go)
* Create MPEG-DASH streamable content using provided [bitcode APIs](https://github.com/eluv-io/content-bitcode), and customize the bitcode for operations such as watermarking, clipping, content insertion, etc.
* Verify content object versions through a blockchain-backed version proof API

In this challenge, competitors are invited to create compelling new applications that utilize the content fabric APIs in the management, distribution, consumption or monetization of digital content. Competitors should note that the end-version of the content fabric will implement a fully trustless security model where the fabric software may run on contributed 3rd party hosts and where participants in the system control their interaction with the platform via its blockchain security. Solutions are invited to exploit these properties!

#### Evaluation Criteria
* Submissions can use any of the  fabric’s APIs including content publishing, streaming, smart contract, and custom bitcode APIs, and will be judged on a few key criteria:
* Creative, correct use of the fabric APIs to publish, stream, personalize and create monetary value around digital content.
* The proposed solution’s benefit to participants in the network, i.e. content consumers, content publishers and content sponsors. Solutions that have positive network effects will receive the highest scores.
* Protection of user’s private data and demonstration of understanding of blockchain security principles.
* Quality of the user experience; applications may include desktop, mobile or SmartTV clients such as using the Roku APIs.

#### Example Code and Slack Channel
We have published [example code](https://github.com/eluv-io/Samples) that use the fabric APIs to stimulate your thinking and to provide starting points, and a [comprehensive javascript client API](https://github.com/eluv-io/elv-client-js) used in the web app examples..  

### Challenge Option 2 - Eluvio Machine Learning Challenge - Audio Tagging

The Content Fabric has potentially unlimited capacity to store metadata classifying the content, and, with the programmability of the bitcode sandbox, to use this metadata to create virtually any customized or personalized media output or to offer personalized, just-in-time searching and interest matching of content in the fabric. At Eluvio, we are building a universal video classification machine to understand different types of videos better, by applying both traditional machine learning algorithms as well as state-of-the-art deep learning architectures. In this competition, you are challenged to produce an end-to-end solution for one specific type of video classification problem: audio classification, where the audio could capture most key information for the corresponding video.

#### Dataset and Baseline Solution
The [training data set](https://drive.google.com/drive/folders/1w_DIUk9QNJcxex5DRaPD__d2t-Zae-Zs?usp=sharing) is a collection of news audios (data/audio/*.wav) with associated tag(s) (data/tags.json). To facilitate your modeling process, we also provide subtitles for each one of these audios (data/subtitles.json). [Here](https://github.com/eluv-io/audio-tagging) you will find both the source code for a baseline solution and datasets for both training and testing. 

#### Evaluation Metrics
Solutions are evaluated the Global Average Precision (GAP) at k, where k=5, using a test set of audios (provided without tags). For each audio, you will submit a list of predicted labels and their corresponding confidence scores. The evaluation takes the predicted labels that have the highest k confidence scores for each audio, then treats each prediction and the confidence score as an individual data point in a long list of global predictions, to compute the Average Precision across all of the predictions and all the audios. If a submission has N predictions (label/confidence pairs) sorted by its confidence score, then the Global Average Precision is computed as:

![formula](https://latex.codecogs.com/gif.latex?%5Csmall%20GAP%20%3D%20%5Csum_%7Bi%7D%5E%7BN%7DP%28i%29%5CDelta%20r%28i%29)

where N is the number of final predictions (if there are 5 predictions for each audio, then N = 5 * #Audios), p(i) is the precision, and r(i) is the recall. A python implementation of GAP can be found [here](https://github.com/eluv-io/audio-tagging/blob/master/src/eval.py).

#### Submission File
For each AudioId in the test set, you must predict a list of labels and their corresponding confidence scores. The file should contain a header and have the following format:

	AudioId,LabelConfidencePairs  
	gmh5wj64Cx8,1 0.5 2 0.3 3 0.1  
	etc. 
 
#### <span style="color:red">Special Requirement</span>

In order to be eligible to compete for the prize, each team’s final submission must include (1) a **submission file** as described above, and (2) a **documented model** and a **training/inference script** that can reproduce the result. The model should take either audios or subtitles as inputs and reproduce the submission file. We are expecting a generalizable audio/text tagging model, thus **<span style="color:red">manual labeling and training on test dataset are strictly forbidden</span>**. This will be verified by Eluvio ML team. Any verification failure will lead to dispute the prize candidacy of the team.

Send an email to calhacks@eluv.io or post on our slack channel for further information/clarification.

## Prizes
* 1st place solution in each category: Xiaomi Mi Electric Scooter or SainSmart 3-D Printer
* 2nd place solution in each category: JVC Noise Cancelling Wireless Headphones
* 3rd place solution in each category: Premium OGIO Rockwell Backpacks
SPECIAL PRIZE :  A ROKU for all team members with the best Roku application 

All prize winners will also enjoy a visit to Eluvio HQ for a deep dive on the Eluvio technology and opportunities for summer internships and full-time positions with our team.