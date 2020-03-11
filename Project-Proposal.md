# Meta-Discussion

[Link to Whonix's formalized Request for Contribution.](https://forums.whonix.org/t/looking-for-contributor-automated-test-suite/5942)

[Link to our forum post, where a core developer answered and presented methods to contribute.](https://forums.whonix.org/t/cs-student-capstone-bachelors-senior-project-for-whonix/8821)

Proposal Author: John Quinn

The other members of team 4.1 should read and evaluate this proposal, and give feedback, as we deliberate to discern the feasibility of this project.



Since the automated testing suite is considered a high priority contribution to the Whonix development team, and the fact that it was the first suggestion to us by a core developer when given a list of our skills, it seems to make a good deal of sense for us to dig deeper into what features this testing suite will require, and if it's scope is too expansive for us to complete for our project this semester.



Since we all completed automated testing suites for 362, this seems like a highly in-demand logical project for us, assuming that, again, it's something we can reasonably complete.

The good part here is that we have a working model from a neighboring distro, Tails, which we can adopt as necessary. Further communications will be required between us and the core developers to truly narrow down exact features, but by judging the model provided to us, we are hoping we can gain a rough understanding as to whether it's worth proceeding down this route.

# Introduction
## Proposed Acronym
The proposed software will be subsequently referred to as the WATS - Whonix Automated Testing Suite in this report. 

## Basic Details

The WATS will operate as a standalone software, which we will contribute to their platform, to be subsequently licensed as GNU GPLv3. Since we are creating GPL software, we have access to other GPL software, this is an advantage.

## Contribution and Contributing Agreements Analysis
[Our contributions to Whonix will follow under these specifications.](https://github.com/Whonix/Whonix/blob/master/CONTRIBUTING.md) Pulling from my business law schooling, the important parts of this license that I have noticed are as follows: 

### Disclaimer
I am not a lawyer, this is not legal advice. Everything I say could be wrong.

### Questionable Validity 
I am somewhat skeptical to the validity of these contracts because one of them violates the rule of consideration (contracts that don't give anything to the other party are invalid). Additionally, Whonix is international so why would this contract be specifically valid in South Carolina? However, the contract contains a [severabilty clause](https://www.whonix.org/wiki/Terms_of_Service?PageSpeed=noscript#Severability) so even if one part of it is invalid, the rest still could be. For our purposes I'm relatively sure we can assume it is accurate. 

### Features in Contract
1. We completely assign our rights to our work. This is actually pretty common, but yeah, it's a thing. We won't own any of it anymore. This means if you decide you hate Whonix later and don't want them to use your code... too bad. 
2. They are operating a company called "Encrypted Support LP" - it seems like they're pulling from the Red Hat business model to get some revenue coming in by selling support to Whonix.
3. Whonix code is still GPLv3 license, but they seem to be retaining the right to sell support to the code we contribute, as well as any other rights. 
4. My understanding is that since we are giving up all of our rights to our code to them, aka "it becomes their code" they could decide to license it under something else. I don't think this could actually happen, or ever would happen, but it's a thing.


### License Proposal
I would like our code to be GPLv3 licensed. As opposed to say, MIT licensed, or Apache Licensed. I personally agree with the GNU foundation and support it's mission, so their license is my preferred for that reason. Of course, we could discuss other licenses too.


# Analysis of Example Provided
Patrick, the Whonix Dev, linked us to the Tails ATS and suggested we model it to design ours. 
The Tails ATS is middleware, operating between Skuli, Dogtail, Cucumber, and Libvirt.


### [Tail's run_test_suite bash script](https://git.tails.boum.org/tails/tree/run_test_suite)
### [Tails' ruby_helper script, which connects sikuli (since sikuli is java, it operates as a bridge)](https://git.tails.boum.org/tails/plain/features/support/helpers/sikuli_helper.rb)
These two above links are my understanding of what the Tails ATS is actually comprised of. Not very much code.

## Brief Analysis of tools surrounding the Tails ATS 

### [Libvirt](https://libvirt.org/) 
I personally use Libvirt on my Arch Linux system, and it's pretty straightforward as to what it does. It's effectively middleware itself, operating to increase user-friendliness for various types of virtualization software ( an API). 

For Tails, libvirt is operating as their common interface, no doubt helping them support QEMU, Virtualbox, etc. 

### [Sikuli](https://github.com/RaiMan/SikuliX1), [Dogtail](https://gitlab.com/dogtail/dogtail)
These are both user GUI automation tools. I suspect we would only have to design our ATS to use one tool. They can add support for more tools on top. 

Sikuli is a java-based tool. Dogtail is python based.

Due to the comments I've heard from current industry professionals at my time at Cyber-Security club, I would prefer to use the Python-based tool. I do have years of Java experience though, so I'm not afraid of working with it.

Therefore, I'd like to use dogtail over the two. This logic is my judgement for Python over Java in general. However, there are other libraries out there for automating GUI, so we are by no means confined to these two tools.

### [Cucumber](https://cucumber.io/)
Cucumber is a commercial 'Behavior-Driven-Development tool' and it seems they're using it's formal language system to write their test cases in. 

We may end up using a different system, but it's very helpful to see them using that. It makes a lot of sense. 

Cucumber is really cool it seems. [Tails explains how it works pretty well.](https://tails.boum.org/contribute/release_process/test/automated_tests/#index3h1).

It seems you can write something that appears to be in relatively plain english.

"Given Tails has booted from DVD and logged in and the network is connected
And I create a 10 GiB disk named "some_disk"
And I plug ide drive "some_disk"
And I start the computer
And the computer boots Tails
And I log in to a new session
And the Tails desktop is ready
And I have a network connection
And Tor is ready"

All of these things test a ton of stuff, and do it using Sikuli and Dogtails to automate the user interactions to actually make those tests happen. Super cool. It's pretty intuitive in it's function too.

### Software Notes
We may end up using completely different software than theirs but, knowing what their software does with their ATS is helpful.

## [Tails Link to their manual test suite, with comments on their automated suite.](https://tails.boum.org/contribute/release_process/test/)

## Proposal to Demonstrate Tails ATS
I've installed Tails before. I could follow the instructions for the Tails ATS, and get it working. I could then demonstrate it for you guys (screenshare, video, etc) if that is needed. It could get us a ton of information. Personally I could see value in throwing on all the verbose options and watching how it executes.

# Proposed Software Specifications

## But what Actually IS the WATS?

Effectively, we'd be creating a Whonix package, ideally packaging it as a .deb per Patrick's specifications. The process to build it should be compatible with this [how-to.](https://www.whonix.org/wiki/Dev/Build_Documentation/security-misc?PageSpeed=noscript)

## the WATS Automates User-Interaction
The example testing suite provided involved automating user interaction with the system. If that is what is truly needed, which I'm sure it would be very helpful, then that narrows down what we are doing significantly. Also, I suspect it will be a good bit easier than other types of ATS. 

## the WATS is Middleware
The WATS should be considered a glue between other components. I suspect this means we will spend a larger amount of time learning the accompanying software and how to work with it, and less time coding than normal. I view this as an advantage, because it should create an overall smaller workload. 

## the WATS is a Continuous Integration Server?
Tails describes their ATS as a way to automatically test all of the changes their developers have put in before making a release. Realistically, this means the WATS will be used on a large scale, to test the entirety of Whonix.

However, we are not creating all the test cases. That is why software like Cucumber seems to be so important. If we create the WATS properly, others can contribute the Cucumber scripts which will perform the actual tests. 

So we'd be creating something that might be a relatively small piece of software, that would need to operate on a relatively large scale. 

## Performance 
I will need to contact Patrick on performance considerations, because this will limit our design. However, I suspect the performance won't have be a major concern for User Interface simulation. BUT, I could be wrong.

## Language

### Proposal - Python for almost Everything, Bash for convenience. Ruby?

I would like to write almost all of this in Python, with some bash scripts if necessary. Python is MUCH easier to write in than other languages. It is just slower in it's execution. However, in this case we would almost certainly not need to use a high-performance language like C. We can make sure of this.

### Tails Uses Ruby
Patrick suggested we could take things from them. I don't know if he means we can use their code but I suspect using any of their code is fair game. However, I do not know Ruby. I suspect we will not need to know it any more than just to understand their current work.

# Testing

For testing our test suite, ideally each member will obtain our package source, and build it inside their own Whonix VM. We need to create a number of test cases. 

Usability testing could be done using our own development environments. Personally, I tend to just code in emacs and command line these days, but we could set up an IDE for us all to use. I have a lot of experience with [IntellJ](https://www.jetbrains.com/idea/) from using Android Studio.

For usability testing, we could pull a version of a Whonix package we know is broken (using past commits and the bug fix history), and write a test case that is designed to catch that bug. 

Testing seems relatively straightforward as long as we can all get our hands on a copy of Whonix, and get it running. I can help anyone who has problems, I have some experience with virtualization software. 

# Conclusion

## Possible Timeline
Ideally, we'd finish the WATS early, and have time to submit it, and then fix any bugs.
This seems to be considered just a mini-software development project. 

### Here's a waterfall approach:
1. Talk to Patrick, decide exact project specifications, exactly what this thing needs to do, Aka performance.
2. Considering requirements and performance considerations, select the software we're going to use.
3. Design it. 
3. Test it on our own.
4. Submit it to Whonix.
5. Fix bugs they report. 

### Here's an agile approach:
(1.)
1. Narrow down major requirements with Patrick to a list of things it could do (aka possible features).
2. Decide on possible features.
3. OK them with Patrick.

(2.)
1. Investigate software to implement those features (aka, do we use Cucumber still?).
2. Decide on possible software.
3. Set up our development environments, aka Whonix, install and test the software, make sure it isn't too hard to use.

(3.)
1. Decide on Language, software architecture (aka, what languages, name our scripts)
2. Study Tails ATS scripts, design our ATS. 
3. Ensure it makes sense, possibly check our design with Patrick.

(4.)
1. Divide up our work into testable submodules.
2. Code it out.
3. Test each submodule. 

(5.)
Repeat previous steps if we run into problems. 
Aka, if software doesn't work, return to step 2. If a feature isn't working out, check back with Patrick at step 1.

I realize I wrote agile much more detailed but, honestly I don't think waterfall is very viable because, it effectively assumes we won't make mistakes and won't want to change anything as we go. I also just have more experience with agile.

Looking at the workload, this is as I expected. The work would be light on the code, in comparison to other projects, but we would spend more time understanding and working with other software components. This is effectively why it will feel very much like "system-administration."

Our output to the user might be just a single command-line utility, such as what Tails seems to have created. I see no reason to build any form of a GUI. That would be our bash script, most likely.

We don't have to use the software Tails uses, but I do like their model so far. It's elegant, easy, and it makes sense. It's just some paper-thin code that ties together a bunch of other larger components written by a lot more people. 

# Disclaimer

I don't know anything for sure, but I think this works for a preliminary proposal. We can go and check all the details if this looks like it can work. I left links all over the place to make checking my work easier. 

I expect at least some of the things on this page to be wrong, because, I covered a ton of ground here. After all, this is really more of a "rough draft" project plan. Polish will probably be needed. 


My current judgement is that this is a viable project, and will very much help further our careers. However, I definitely don't see everything, my work is rough, and of course I just work here. Looking forward to the discussion on the topic.