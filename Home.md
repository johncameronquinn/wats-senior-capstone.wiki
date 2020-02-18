### Welcome to the Whonix Automated-Testing-Suite Development Repository

This wiki will operate as both information for the repository and a demo for the wiki documentation to accompany the working tool.

Demo wiki pages should be separate from the repo-specific documentation, to make publishing to the real wiki in the future easier.

***

## Installation

To avoid confusion, this installation is specifically for contributors to the testing tool's development itself. 

Installation for developers who want to simply use the tool should be different, and ideally simply:

      `sudo apt install whonix-debian-ats`

However, to contribute, we will need to download dependencies. In the future, even this could be simplified to:

      `sudo apt install whonix-debian-ats-dev`

As of writing, manual installation is required.

### Manual Installation

from stock Whonix, first we grab dependencies

      `sudo apt install python-pip`

then,

`pip install behave`

_(unfinished)_
