This page gathers together Spring 4 upgrade information and planning activities, it also documents the discussion/decision around delaying the GeoServer 2.9 release (due to Spring 3 incompatibility with Java 8).

# Spring 4 Upgrade

Justin has done some checks in October:
- servlet api upgrade (at least 3.0)
- mock runner library does not go that high (spring has its own mock runner)
  - mechanical change, but not dropin replacing
- security
  - cas, ldap, security modules in general:
    - Andrea emphasis manual testing
    - Especially manual testing for CAS (it is a rewrite, not just an update)

What will be affected?
- Note jdbconfig / jdbcconfig disk quota are hit by this upgrade
- How much will geofence rest be affected? due to use of spring rest api

## Schedule

1. start feature branch https://github.com/geoserver/geoserver/tree/spring4-upgrade
   - :white_check_mark: all core modules compile
   - merge spring-test work from aaime (https://github.com/aaime/geoserver/tree/mockrunner-spring)
2. Upgrades
   - Upgrade to Servlet 3.0
   - Migrate tests from mock runner to spring-test
3. GWC - also uses spring and will require update
4. GeoFence
5. Extensions
   - security
   - security cas - no feedback from christian (may not be ready in time for release)
6. community modules
7. test: breakout groups to migrate / test problem areas
8. merge feature branch, release 2.9-beta2
9. integration testing: will require test plan and environment
   - cite tests
   - security LDAP testing
   - security CAS testing
10. release 2.9-rc1 and 2.9.0 release

See headings below for research and planning on specific topics.

## Upgrade to Servlet 3.0.

Only thing like to be tricky is additional security methods (login and logout).

Q: Use annotations rather than web.xml?
> May be useful, ask on mailing list

Q: split web.xml into web-fragment.xml?
> Not really needed since we use spring to allow jars to advertise a new servlet

Q: Use of Asynchronous?
> May be useful for long running WPS requests

References:
* http://stackoverflow.com/questions/1638865/what-are-the-differences-between-servlet-2-5-and-3

## Security

Security api tends to change quite a bit between spring release.

### CAS

This module has been identified as heavily broken by api change.

### LDAP

Requires integration/test plan. 

## Mock Runner to Spring-Test Migration

This is likely to be the most lines of code changed, but very low risk.

* branch: https://github.com/aaime/geoserver/tree/mockrunner-spring

The plan was simple, use spring-test, which provides similar classes, by:

1) creating a set of mockrunner replacements that were simple subclases of the spring-test ones (put in the platform module, which everything depends on)

2) remove the mockrunner dependencies and replace them with spring-test in pom files

3) perform any adaptation necessary for method and behavior incompatibilities between the two sets of classes
   
4) refactor out the subclasses leaving the code using directly sprint-test

**Progress**

* core building
* extension building
* community modules - could not fix everything

Initial work can be found here https://github.com/aaime/geoserver/tree/mockrunner-spring

In particular, it's split in three commits:

* pom file modifications: https://github.com/aaime/geoserver/commit/144a178bd8618b0c6b96d1ef91ce3f83a8132ed3
* set up the sprint-test subclasses as mockrunner wannabes and work out the differences in API and behavior: https://github.com/aaime/geoserver/commit/7ad36b3e3d967b28b8c9d177705724be44e2b78a
* refactor away the mockrunner wannabe sublasses: https://github.com/aaime/geoserver/commit/2d5839e21aea1267533df2467e7b53cbcc630309

**Planning**

* If we go for the Spring upgrade, see this as Andrea's contribution to the upgrade, and merge it soon
* If we do not go for the Spring upgrade, no problem, it's still useful work, let's merge it right after the RC gets cut, on the new 2.10.x master? Downside, we'll have to live longer with some difficulty in backporting for new tests that are low level enough to care about servlet API
* Continue work on community modules in -PcommunityRelease (script, rest-ext)

## GeoWebCache

- Also using Spring and needs to update it both to fix the Java8 ASM problem and to remain compatible with GeoServer
- Spring 3.1.1
- Very old predecessor to Spring Security: Acegi 1.0.7
- Spring JDBC
 - Metastore Remover
  - Rarely used (only when upgrading from versions <= 1.3
  - No unit tests
 - Diskquota JDBC


# Spring 3 incompatibility with Java 8

With the GeoServer 2.9-beta going out we have found an incompatibility with Java 8 and the *asm* bytecode manipulation library used by Spring 3.

Q: Like what?
> Internet research indicates ASM used to inspect a class structure and create dynamic proxies, so this should only happen if classes uses Java 8 byte code. Andrea researches shows the surefire way to cause this try to proxy a bean that uses Java 8 default method, or use java 8 syntax in a class that needs to be instantiated by Spring.

Q: Where is this happening? A: Kevin working on a GWC feature branch that causes this issue
> The feature branch introduces this problem by writing a method using java 8 syntax, no change to GeoServer interfaces, no introduction of default methods etc...
>
> Kevin has found the problem here (https://github.com/smithkm/geowebcache/commits/wmscap-refresh) in a feature branch of GWC. This is happening as Spring reads the class via asm to figure out the constructor arguments. Unit tests for GWC do not use spring, so this was only found late in the game during manual testing.

Response:

| member              | Build & Run with Java 8 | Delay Release for Spring 4 Update  |
| ------------------- | ---------------------- | -------------------------- |
| Alessio Fabiani     |                        | :white_check_mark:         |
| Andrea Aime         |                        | :white_check_mark:         |
| Ben Caradoc-Davies  |                        | :white_check_mark:         |
| Brad Hards          | :8ball: | :8ball: |
| Christian Mueller   |                        | :white_check_mark:         |
| Ian Turton          |                        |:white_check_mark: |
| Jody Garnett        |                        | :white_check_mark:         |
| Jukka Rahkonen      |                        | :white_check_mark:         |
| Kevin Smith         |                        | :white_check_mark:         |
| Simone Giannecchini |                        | :white_check_mark:         |

# Temp Fix: Build and Run with Java 8 carefully

Build and run with Java 8, be careful, and depend on testing.

For this plan we *can* set the compile target=1.7 byte code to catch any use of Java 8 syntax in the codebase. The use of target=1.7 bytecode is not strictly required, it is just safer.

The approach would be to avoid the use of any Java 8 features ... in any bean that will be instantiated by spring.

Without the use of target=1.7 any java code that is not created by spring could make use of Java 8 features.

Pros:
- This would keep our current release schedule, opening master up to spring 4 migration in march for a GeoServer 2.10 timeframe.
- No change to bi-annual release schedule
- Users could run with confidence on Java 8? Meeting security policies without licensing Java 7 from oracle.
- Andrea strongly advocated for this solution
- This would keep our current release schedule, opening master up to spring 4 migration in march for a GeoServer 2.10 timeframe.
- No change to bi-annual release schedule
- Users could run with "some" confidence (safety in numbers) on Java 8, would really reply on build box and user list testing

Cons
- This plan risks application stability, possibly an acceptable risk for a bad situation
- Developers would be unwise (or prevented with target=1.8) from use Java 8 features (since they are risky and may accidentally breaking things)
- Even with target=1.7 we are at risk from GeoTools 15 beans (or those working on custom extensions built with Java 8)
- We would still need to migrate to Spring 4 pretty much now, but would have "more time" to get it right
- Less "pressure" means less chance to get this issue handled promptly, funded and resolved

**timeframe**

march 1st:
- (done) review amount of work to back out java 8 use, minimal work needed
- ask PSC to decide on course of action
 
short-term:
- Start the 2.9.x branch and back out java 8 use
- Estimate: 1-2 days to set target=1.7 and backout any use of Java 8
- Issue 2.9-RC1 on March 3rd, 2.9.0 March 18th (according to schedule)

long-term:
- Find finding/support to do the Spring 4 upgrade for GeoServer 2.10 (six month development window)
- Spring 4 migration would still represent an outstanding risk (nobody wants to go through another wicket sprint experience)

**research**

Q: How much work to backup Java 8 use for GeoServer 2.9?
> This would be a 2-3 days. Is this worth it?

Q: How many classes effected on master?
> Changing jre and target=1.7 in eclipse show 35 errors (mostly lambda and function use)

Q: How stable is 2.9 series?
> Andrea has some experience running GeoServer 2.9 in production: building on Java 8 for 2 months, a couple 2.9 systems in preproduction testing

Q: Would we need to make a target=1.7 change to GeoTools?
> Looks like Spring ASM also touches on constructor arguments, so maybe ...

## Upgrade Now: Delay Release and Migrate to Spring 4

Migrate to Spring 4 now, delaying the GeoServer 2.9 release.

This requires us to Extend GeoServer 2.8 time line:
- We will need to backport some work need to backport (UTF-GRID for geosolutions customer commitments, wps remote, etc...)

Pros:
- We would update spring now ... and avoid what happened to wicket
- Developers able to use Java 8 features
- less project risk
- Users could run with confidence on Java 8 (Meeting security policies without licensing Java 7 from oracle).

Cons:
- Delay to release schedule (2-3 months), would need to restore schedule or use 9 month schedule
- can we do this quickly and safely?

**timeframe**

march 1st:
- (done) andrea has looked into migration to spring mock library - thanks!
- (done) Ask christian about cas security changes identified by justin
- (pending) Ask PSC to decide on course of action
 
short-term:
- adjust roadmap, write blog post
- perform spring 4 upgrade immediately
  - compile: 2-3 weeks to get core application working
  - extensions (special attention to security, and security-cas)
  - community
  - test: migrate tests from mock runner to spring-test
  - integration: CITE, security LDAP, security CAS

long-term:
- GeoServer 2.9 release would be delayed 2-3 months
- Spring 4 migration would be taken care of immediately (and would not represent an outstanding risk)

**research**

Checking with key stakeholders:
* Boundless - in favour of this, willing to commit resources to see this happen
* GeoSolutions - require a release delay of three months, in favour but will need to scramble to meet customer contracts (example backporting work).

Q: How difficult is it to update security CAS?
> Want to hear back from christian (CAS is a risk identified above)