# Contributing to Brainchop

Welcome again to brainchop, and thank you for taking the time to contribute! 

The following is our set of guidelines to ease your contribution. 

#### Table Of Contents

[Code of Conduct](#code-of-conduct)

[How To Contribute?](#how-can-i-contribute)
  * [Reporting Bugs](#reporting-bugs)
  * [Suggesting Enhancements](#suggesting-enhancements)
  * [Your First Code Contribution](#your-first-code-contribution)
  * [Pull Requests](#pull-requests)



## Code of Conduct

This project and everyone participating in it is governed by the [Code of Conduct](CODE_OF_CONDUCT.md). By participating, you are expected to uphold this code. Please report unacceptable behavior to [atom@github.com](mailto:atom@github.com).

## Having a question? 

> **Note:** Please don't file an issue to ask a question. You'll get faster results by using the resources below.

* [Brainchop Discussions Board](https://github.com/brainchop/brainchop/discussions)
* [Brainchop FAQ](wiki/faq/)

## What should I know before I get started?

### Project Structure

Project-Structure
==================

Brainchop Project structure

Folder structure  
=========================
  * **Root**  
    * style 
    * lib
    * js 
       * mainMeshNetFunctions.js ( Brainchop main functions)
       * mainNiftiReadingFunctions.js (Nifti functions)
       * mainParameters.js 
    * python  
    * MRI (data) 
    * ExperimentalMode 
    * ModelToLoad (Models)
       * model11_gw_ae 
           * colorLUT.json (Seg ROI Color Data)
           * labels.json (Seg ROI Labels)
           * group1-shard1of1.bin (Model Weights Binary file)
           * model.json (Model Json file)         
 


## How Can I Contribute?

### Reporting Bugs

Bugs are tracked as [GitHub issues](https://guides.github.com/features/issues/). To report a bug create an issue  to explain the problem and include additional details to help maintainers reproduce the problem:

* **Use a clear and descriptive title** for the issue to identify the problem.
* **Describe the exact steps which reproduce the problem** in as many details as possible. 
* **Provide specific examples to demonstrate the steps**. 
* **Describe the behavior you observed after following the steps** 
* **Explain which behavior you expected to see instead and why.**
* **Include screenshots and animated GIFs** 


Include details about your configuration and environment:

* **Which version of OS, Browser, GPU, CPU are you using**?
* **What size of RAM you are using**?
* **Which model you used with the  problem**?




### Your First Code Contribution

Unsure where to begin contributing to Atom? You can start by looking through these `beginner` and `help-wanted` issues:

* [Beginner issues][beginner] - issues which should only require a few lines of code, and a test or two.
* [Help wanted issues][help-wanted] - issues which should be a bit more involved than `beginner` issues.

Both issue lists are sorted by total number of comments. While not perfect, number of comments is a reasonable proxy for impact a given change will have.

If you want to read about using Atom or developing packages in Atom, the [Atom Flight Manual](https://flight-manual.atom.io) is free and available online. You can find the source to the manual in [atom/flight-manual.atom.io](https://github.com/atom/flight-manual.atom.io).

#### Local development

Atom Core and all packages can be developed locally. For instructions on how to do this, see the following sections in the [Atom Flight Manual](https://flight-manual.atom.io):

* [Hacking on Atom Core][hacking-on-atom-core]
* [Contributing to Official Atom Packages][contributing-to-official-atom-packages]

### Pull Requests

The process described here has several goals:

- Maintain Atom's quality
- Fix problems that are important to users
- Engage the community in working toward the best possible Atom
- Enable a sustainable system for Atom's maintainers to review contributions

Please follow these steps to have your contribution considered by the maintainers:

1. Follow all instructions in [the template](PULL_REQUEST_TEMPLATE.md)
2. Follow the [styleguides](#styleguides)
3. After you submit your pull request, verify that all [status checks](https://help.github.com/articles/about-status-checks/) are passing <details><summary>What if the status checks are failing?</summary>If a status check is failing, and you believe that the failure is unrelated to your change, please leave a comment on the pull request explaining why you believe the failure is unrelated. A maintainer will re-run the status check for you. If we conclude that the failure was a false positive, then we will open an issue to track that problem with our status check suite.</details>

While the prerequisites above must be satisfied prior to having your pull request reviewed, the reviewer(s) may ask you to complete additional design work, tests, or other changes before your pull request can be ultimately accepted.
