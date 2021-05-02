1. [Find an issue](https://github.com/TheOdinProject/curriculum/labels/help%20wanted) tagged with help wanted you want to work on. Depending on the issue, you can choose to work on one or more acceptance criteria. Please comment on the issue stating what you'd like to work on and wait to be assigned before working on it. 

If you would like to propose a change that is not covered in an open issue, you can create a new issue. **If the change is fairly small, such as fixing a typo or updating a link, you can submit a PR to propose the change.**

2. Download the curriculum to your local machine
   * Fork and clone the curriculum to your local machine, use [this guide](https://help.github.com/articles/fork-a-repo/) if you don't know how to do that
   * Set the upstream remote so you can keep your copy of the curriculum synced with the original. To do that go to your terminal and `cd` into your cloned odin project curriculum directory. Then use one of the following commands:

    If you have ssh set up with Git
    ```
    $ git remote add upstream git@github.com:TheOdinProject/curriculum.git
    ```
    Otherwise
    ```
    $ git remote add upstream https://github.com/TheOdinProject/curriculum.git
    ```

3. Before you start working on your issue create a branch and name it like the following examples:
If its a new lesson
  ```
  $ git checkout -b lesson/new-lesson-name`
  ```

  If it's a part of a lesson
  ```
  $ git checkout -b lesson/new-lesson-section-name`
  ```

  If its a typo or grammar fix
  ```
  $ git checkout -b fix/what-you-fixed`
  ```

  If you are working on a new lesson or part of new lesson please work in the template which is linked to in the issue you have chosen.


4. When you have finished and are ready to submit a Pull request:

  Push your branch to your fork
  ```
  $ git push origin <your branch name here>
  ```

  Create a pull request
   * Go to your fork on Github after you have pushed up your branch. A new button should be visible near the top of the page. It will allow you to create a pull request to the original Odin Project Repo.

  * Please Link to the issue your pull request resolves in the body of your pull request.


## Need Help with Anything Here?
Please let us know if you require any help doing any of the steps in this guide in our [Discord's contribution-suggestions channel](https://discordapp.com/channels/505093832157691914/540903304046182425)