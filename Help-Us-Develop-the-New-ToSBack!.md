[1]: https://github.com/tosdr/ToSBack3
[2]: https://www.eff.org/deeplinks/2013/01/campus-party-brazil-hackathon-liberty-enhancing-tech-project-tosback "TOSBack Hackathon at Campus Party Brazil"
[3]: http://www.jamesshore.com/Blog/Red-Green-Refactor.html "Red-Green-Refactor"
[4]: https://github.com/blog/831-issues-2-0-the-next-generation "Github Issue Tracker"
[5]: http://betterspecs.org/#factories "Use factories instead of fixtures"
[6]: https://github.com/pvande/differ "Differ Gem"
[7]: https://github.com/tosdr/ToSBack3/issues "ToSBack3 Issue Tracker"
[8]: http://railscasts.com/episodes/328-twitter-bootstrap-basics "Railscasts: Bootstrap Basics"
[9]: http://sass-lang.com/ "Sass CSS Preprocessor"
[annotate]: https://github.com/ctran/annotate_models "Annotate Gem"
[layouts]: http://guides.rubyonrails.org/layouts_and_rendering.html "Ruby on Rails Guides: Layouts and Rendering"
[pagination_101]: https://gist.github.com/622561 "Pagination 101"
[rulecontrib]: https://www.eff.org/deeplinks/2013/01/campus-party-hackathon-making-rule-contribution-tosback "TOSBack Hackathon: How to Make a Rule Contribution"
[skinny]: http://weblog.jamisbuck.org/2006/10/18/skinny-controller-fat-model "Skinny Controller, Fat Model"
[tosback2]: https://github.com/tosdr/tosback2 "TOSBack2"
[XSS]: http://guides.rubyonrails.org/security.html#cross-site-scripting-xss "Cross-Site Scripting"

Help Us Develop the New ToSBack!
================================

We could use your help building the new Rails version of ToSBack! The [hackathon][2] page has a good overview of basic site functionality if you aren't familiar, and this page should help you see how the components come together. Open your favorite text editor and start contributing!

What We Want to Build
---------------

Here's a basic description of how it should come together:

1. Policy information in the policies table that isn't marked as "needs_revision" will be scheduled to scrape policy data from the original site and added to the "crawls" table.
1. Users will submit new or modified policy information into a "pending_changes" model.
1. Admins will approve the "pending_changes" and "crawls" (scrape data) before it is visible to most users.
1. Approving crawls will replace the current data in the policies table and add a row to the versions table.
	* ToSBack will email users that have subscribed to the policy being changed.

This how the models should be associated:

![ToSBack Model Associations](http://jimmstout.com/wp-content/uploads/2013/01/tosbackdb.png)

### Storing the versions

With [TOSBack2][tosback2], the focus was just to get the scraper working with a good set of rules to use as a foundation. The HTML was being stripped from the crawl data [with the 'sanitize' gem](https://github.com/tosdr/tosback2/blob/master/rubycode/tosback.rb#L242).

In the new version of TOSBack, we will most likely keep the full archive in the database and filter the content using xpath. (Even then, we would probably only store a new version the full archive if something within the CSS selector changed or we would be saving every new useless change, e.g. new comments, related articles, etc..) The final implementation will try to balance full archive flexibility with security and performance.

### Contributing!

Would you like to contribute? Awesome! Here are some general guidelines to remember:

* Write a failing test _before_ implementing the new feature ([Red-Green-Refactor][3]).
* Keep the controllers and views [skinny][].
* ToSBack is using [factories][5] and RSpec instead of fixtures and Test::Unit.
* Add the feature you're working on to the [issue tracker][7] if it's not there already!

### Here are some tasks to get us started! ###

* [Annotating][annotate] our models, tests, fixtures, and factories.
* Add a planned model or controller (with tests and basic validations) that hasn't been implemented yet.
* Use [layouts and partials][layouts] to begin building a DRY header and footer area.
* Modify sites\#index to display recently changed policies first.
* Update policy\#show action (individual policy)
	* User can choose between available versions.
    * App should display the [diff][6] of the versions chosen.
* Secure any location that may be vulnerable to [XSS][].

### Not a Rails Developer? ###

* Style the [pagination links][pagination_101]!
* Add some [Sass][9] or [Bootstrap][8] it!
* Submit a [rule][rulecontrib] to help us build our database of online policies!

### Have Questions? ###

Join the #tosback channel on irc.oftc.net if you have any questions and we'll be glad to help!