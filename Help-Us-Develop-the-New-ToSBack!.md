[1]: https://github.com/tosdr/ToSBack3
[3]: http://www.jamesshore.com/Blog/Red-Green-Refactor.html "Red-Green-Refactor"
[4]: https://github.com/blog/831-issues-2-0-the-next-generation "Github Issue Tracker"
[5]: http://betterspecs.org/#factories "Use factories instead of fixtures"
[6]: https://github.com/pvande/differ "Differ Gem"
[7]: https://github.com/tosdr/ToSBack3/issues "ToSBack3 Issue Tracker"
[8]: http://railscasts.com/episodes/328-twitter-bootstrap-basics "Railscasts: Bootstrap Basics"
[9]: http://sass-lang.com/ "Sass CSS Preprocessor"
[annotate]: https://github.com/ctran/annotate_models "Annotate Gem"
[partials]: http://guides.rubyonrails.org/layouts_and_rendering.html#using-partials "Rails Guide: Layouts and Partials"
[rulecontrib]: https://www.eff.org/deeplinks/2013/01/campus-party-hackathon-making-rule-contribution-tosback "TOSBack Hackathon: How to Make a Rule Contribution"
[schema]: https://github.com/tosdr/ToSBack3/blob/master/db/schema.rb "ToSBack3's DB Schema"
[skinny]: http://weblog.jamisbuck.org/2006/10/18/skinny-controller-fat-model "Skinny Controller, Fat Model"
[tasks]: https://github.com/tosdr/ToSBack3/tree/master/lib/tasks "Rake tasks for ToSBack3"
[tosback2]: https://github.com/tosdr/tosback2 "TOSBack2"
[XSS]: http://guides.rubyonrails.org/security.html#cross-site-scripting-xss "Cross-Site Scripting"

Help Us Develop the New ToSBack!
================================

We could use your help building the new Rails version of ToSBack! The ToSBack3 [readme][1] has a good overview of basic site functionality if you aren't familiar, and this page should help you see how the components come together. Open your favorite text editor and start contributing!

What We Want to Build
---------------

Here's a basic description of how it should come together:

1. Policy information in the policies table that isn't marked as "needs_revision" will be scheduled to scrape policy data from the original site and added to the "crawls" table.
1. Admins will approve the "pending_changes" and "crawls" (scrape data) before it is visible to most users.
1. Approving crawls will replace the current data in the policies table and add a row to the versions table.
1. Users will be able to view which policies have changed and view a diff of what has changed.

Eventually, we may have a way for users to easily help us add policies and subscribe to the changes that they're interested in.

This is an early diagram of the relationships between tables, but it's still pretty accurate:

![ToSBack Model Associations](http://jimmstout.com/wp-content/uploads/2013/01/tosbackdb.png)

Take a look at the current DB schema [here][schema].

### Storing the versions

With [TOSBack2][tosback2], the focus was just to get the scraper working with a good set of rules to use as a foundation. The HTML was being stripped from the crawl data [with the 'sanitize' gem](https://github.com/tosdr/tosback2/blob/master/rubycode/tosback.rb#L242).

In the new version of TOSBack, we will keep the full archive in the database (full_page column) and also store the policy filtered by xpath. (We still only plan to store a new version the full archive if something within the CSS selector changed or we would be saving every new useless change, e.g. new comments, related articles, etc..) The final implementation will try to balance full archive flexibility with security and performance.

### Contributing!

Would you like to contribute? Awesome! Here are some general guidelines to remember:

* Write a failing test _before_ implementing the new feature ([Red-Green-Refactor][3]).
* Keep the controllers and views [skinny][].
* ToSBack is using [factories][5] and RSpec instead of fixtures and Test::Unit.
* Add the feature you're working on to the [issue tracker][7] if it's not there already!

### Here are some tasks to get us started! ###

Now, we have a separate DB table called "notifications" that's being modified by [ToSBack2][tosback2], but one of the next steps is importing the good data that we have in the ToSBack2 repo and crawling sites directly into the ToSBack3 DB. Work is already being done on getting a working import/export for the XML rules and the versions that we have stored in text files (see the [rake tasks][tasks]), but we will have to begin to work on how to display those things. Here are some tasks I see in ToSBack's future:

* Use the crawler code from ToSBack2 as a foundation, but update it to work with our ActiveRecord models.
* Strip out the authentication code for now so we can focus on getting a working diff system out there.
	* (use devise later)
* Maybe use [partials][] to build some extra content for some of the pages that seem empty.
* Modify the index page to use updated versions from our policies table _as_ the notifications instead of having a separate table.
* Secure any location that may be vulnerable to [XSS][].

### Not a Rails Developer? ###

* DRY up the CSS by making it [sassy][9]!
* Submit a [rule][rulecontrib] to help us build our database of online policies!

### Have Questions? ###

Join the #tosback channel on irc.oftc.net if you have any questions and we'll be glad to help!
