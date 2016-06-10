###### <span class="c14">PLAY 1</span>

## <span class="c3 c9">Understand what people need</span>

### <span class="c3 c9">Checklist</span>

1.  <span class="c3">Early in the project, spend time with current and prospective users of the service</span>

<span class="c3">Evaluated experience of those who have foster/adopted.  Reviewed some websites.  Considered what was important in terms of locating agencies.</span>

1.  <span class="c3">Use a range of qualitative and quantitative research methods to determine people’s goals, needs, and behaviors; be thoughtful about the time spent</span>

<span class="c3">No time. Would like to engage focus groups and do research, collect data, etc.  Time is limited, and given requirements not necessary.</span>

1.  <span class="c3">Test prototypes of solutions with real people, in the field if possible</span>

<span class="c3">Must.</span>

1.  <span class="c3">Document the findings about user goals, needs, behaviors, and preferences</span>

<span class="c3">Must.  </span>

1.  <span class="c3">Share findings with the team and agency leadership</span>

<span class="c3">Use google hangouts when not colocated.</span>

1.  <span class="c3">Create a prioritized list of tasks the user is trying to accomplish, also known as “user stories”</span>

<span class="c3">See User Story notecards</span>

1.  <span class="c3">As the digital service is being built, regularly test it with potential users to ensure it meets people’s needs</span>

<span class="c3">Yes.</span>

### <span class="c3 c9">Key Questions</span>

*   <span class="c3">Who are your primary users?  Families.</span>
*   <span class="c3">What user needs will this service address?</span>

<span class="c3">Ability to register, create, modify profiles, lookup agencies.</span>

*   <span class="c3">Why does the user want or need this service?</span>

<span class="c3">Difficult to find agencies that support foster/adopt.  Often agencies cater to a specific demographic, e.g., religious persuasion, children with unique needs.</span>

*   <span class="c3">Which people will have the most difficulty with the service?</span>

<span class="c3">Joe, do you have some insight here?</span>

*   <span class="c3">Which research methods were used?</span>

<span class="c3">N/A</span>

*   <span class="c3">What were the key findings?</span>

<span class="c3">Ease of navigation is key.  Responsive design is key.  </span>

*   <span class="c3">How were the findings documented?</span>

<span class="c3">Where can future team members access the documentation? Stored in git repository.</span>

*   <span class="c3">How often are you testing with real people?</span>

<span class="c3"></span>

###### <span class="c14"></span>

* * *

###### <span class="c14"></span>

###### <span class="c14">PLAY 2</span>

## <span class="c3 c9">Address the whole experience, from start to finish</span>

### <span class="c3 c9">Checklist</span>

1.  <span class="c3">Understand the different points at which people will interact with the service – both online and in person</span>

<span class="c3">All online.</span>

1.  <span class="c3">Identify pain points in the current way users interact with the service, and prioritize these according to user needs</span>

<span class="c3">Mostly registration and agency lookup.  Suresh, Joe, Money to add thoughts.</span>

1.  <span class="c3">Design the digital parts of the service so that they are integrated with the offline touch points people use to interact with the service</span>

<span class="c3">All online</span>

1.  <span class="c3">Develop metrics that will measure how well the service is meeting user needs at each step of the service</span>

<span class="c3">Setup monitoring.  AWS too costly.  </span>

<span class="c16">It looks like AWS offers the following:</span>

<span class="c16">   Amazon CloudWatch - Monitor Resources and Applications</span>

<span class="c16">AWS CloudFormation - Create and Manage Resources with Templates</span>

<span class="c16">AWS CloudTrail - Track User Activity and API Usage</span>

<span class="c16">AWS Config - Track Resource Inventory and Changes</span>

<span class="c16">AWS OpsWorks - Automate Operations with Chef</span>

<span class="c16">AWS Service Catalog - Create and Use Standardized Products</span>

<span class="c16">Trusted Advisor - Optimize Performance and Security</span>

<span class="c16">Can we setup CloudWatch and maybe CloudTrail?</span>

<span class="c3"></span>

<span class="c3"></span>

<span class="c16">@eric… sure we can set up cloudwatch and cloudtrail for the project.. though Just an FYI not many companies tie to AWS tools due to costs and portability issues also they sometimes run hybrid cloud which restricts them to use such proprietary tool across ... there are lots of other open source monitoring tools are available like nagios, sensu, zabbix which are the top 3 picks..</span>

### <span class="c3 c9">Key Questions</span>

*   <span class="c3">What are the different ways (both online and offline) that people currently accomplish the task the digital service is designed to help with?</span>

<span class="c3">Telephone, in person perhaps.  Word of mouth. Web searches.</span>

*   <span class="c3">Where are user pain points in the current way people accomplish the task?</span>

<span class="c3">IDK.  Joe, any thoughts?</span>

*   <span class="c3">Where does this specific project fit into the larger way people currently obtain the service being offered?</span>
*   <span class="c3">What metrics will best indicate how well the service is working for its users?</span>

<span class="c3">We should gather user feedback for registered users; should allow guests to also do lookups.</span>

###### <span class="c14"></span>

* * *

###### <span class="c14"></span>

###### <span class="c14">PLAY 3</span>

## <span class="c3 c9">Make it simple and intuitive</span>

### <span class="c3 c9">Checklist</span>

1.  <span class="c3">Use a simple and flexible design style guide for the service. Use the</span> <span class="c6">[U.S. Web Design Standards](https://www.google.com/url?q=https://playbook.cio.gov/designstandards&sa=D&ust=1465537928148000&usg=AFQjCNFwHr0anvlzOoiJpA9iWfjihjUFDA)</span><span class="c3"> as a default</span>

<span class="c3">Guys, we should do this. Do we have time?</span> <span class="c19">[https://standards.usa.gov/getting-started/](https://www.google.com/url?q=https://standards.usa.gov/getting-started/&sa=D&ust=1465537928149000&usg=AFQjCNHRDkMaZhcvkVJiszvGe9BimN0ZoA)</span>

<span class="c3"></span>

1.  <span class="c3">Use the design style guide consistently for related digital service</span>

<span class="c3">Yes.</span>

1.  <span class="c3">Give users clear information about where they are in each step of the process</span>

<span class="c3">Simple design.  Let’s put tabs across the top to show where user is in the process.  Not complex workflow, so should be easy.</span>

1.  <span class="c3">Follow accessibility best practices to ensure all people can use the service</span>

<span class="c3">ADA?</span> <span class="c3">Section 508 Accessibility compliance?   Could use</span><span class="c3">[ HiSoftware Cynthia Says Portal](https://www.google.com/url?q=http://www.cynthiasays.com/&sa=D&ust=1465537928152000&usg=AFQjCNGFO5CtEeOTd9yJLBWKaps9ys-Fpw)</span><span class="c3">, identifies content errors.  Wave4 also provides a similar capability as do FireEyes, and Tenon.  </span>

<span class="c3">Normally work closely with stakeholders and end users as a final validation for accessibility.  </span>

1.  <span class="c3">Provide users with a way to exit and return later to complete the process</span>

<span class="c3">Yes.  Save as you go. Just registration data.  Money, make sure this isn’t one big save @ the end! :)</span>

1.  <span class="c3">Use language that is familiar to the user and easy to understand</span>

<span class="c3">Yes.</span>

1.  <span class="c3">Use language and design consistently throughout the service, including online and offline touch points</span>

### <span class="c3 c9">Key Questions</span>

*   <span class="c3">What primary tasks are the user trying to accomplish?</span>

<span class="c3">Registration and agency lookup.</span>

*   <span class="c3">Is the language as plain and universal as possible?</span>

<span class="c3">Yes.</span>

*   <span class="c3">What languages is your service offered in?</span>

<span class="c3">Only English for now.</span>

*   <span class="c3">If a user needs help while using the service, how do they go about getting it?</span>

<span class="c3">Defer.</span>

*   <span class="c3">How does the service’s design visually relate to other government services?</span>

<span class="c3">Which government? :)</span>

###### <span class="c14"></span>

* * *

###### <span class="c14"></span>

###### <span class="c14">PLAY 4</span>

## <span class="c3 c9">Build the service using agile and iterative practices</span>

<span></span>

<span>Always!</span>

### <span class="c3 c9">Checklist</span>

1.  <span class="c3">Ship a functioning “minimum viable product” (MVP) that solves a core user need as soon as possible, no longer than three months from the beginning of the project, using a “beta” or “test” period if needed</span>

<span class="c3">Focus on registration and lookup.</span>

1.  <span class="c3">Run usability tests frequently to see how well the service works and identify improvements that should be made</span>
2.  <span class="c3">Ensure the individuals building the service communicate closely using techniques such as launch meetings, war rooms, daily standups, and team chat tools</span>

<span class="c3">Always.  Google hangouts, Skype, when not in office.</span>

1.  <span class="c3">Keep delivery teams small and focused; limit organizational layers that separate these teams from the business owners</span>

<span class="c3">No hierarchy!</span>

1.  <span class="c3">Release features and improvements multiple times each month</span>

<span class="c3">I wish we had a month!</span>

1.  <span class="c3">Create a prioritized list of features and bugs, also known as the “feature backlog” and “bug backlog”</span>

<span class="c3">Backlog.txt</span>

<span class="c3"></span>

1.  <span class="c3">Use a source code version control system</span>

<span class="c3">git</span>

1.  <span class="c3">Give the entire project team access to the issue tracker and version control system</span>

<span class="c3"></span>

1.  <span class="c3">Use code reviews to ensure quality</span>

<span class="c3"></span>

### <span class="c3 c9">Key Questions</span>

*   <span class="c3">How long did it take to ship the MVP? If it hasn’t shipped yet, when will it?</span>

<span class="c3">Stood up locally in a couple days. Pretty minimal.</span>

*   <span class="c3">How long does it take for a production deployment?</span>

<span class="c3"></span>

*   <span class="c3">How many days or weeks are in each iteration/sprint?</span>

<span class="c3">Hours.</span>

*   <span class="c3">Which version control system is being used?</span>

<span class="c3">Git. Jenkins.</span>

*   <span class="c3">How are bugs tracked and tickets issued? What tool is used?</span>

<span class="c3">For now text file.</span>

*   <span class="c3">How is the feature backlog managed? What tool is used?</span>

<span class="c3">It’s a prototype.  Constant communication via Google hangouts.</span>

*   <span class="c3">How often do you review and reprioritize the feature and bug backlog?</span>

<span class="c3"></span>

*   <span class="c3">How do you collect user feedback during development? How is that feedback used to improve the service?</span>

<span class="c3">When not co-located lets use google hangout.</span>

*   <span class="c3">At each stage of usability testing, which gaps were identified in addressing user needs?</span>

###### <span class="c14"></span>

###### <span class="c14">PLAY 5</span>

## <span class="c3 c9">Structure budgets and contracts to support delivery</span>

### <span class="c3 c9">Checklist</span>

1.  <span class="c3">Budget includes research, discovery, and prototyping activities</span>
2.  <span class="c3">Contract is structured to request frequent deliverables, not multi-month milestones</span>
3.  <span class="c3">Contract is structured to hold vendors accountable to deliverables</span>
4.  <span class="c3">Contract gives the government delivery team enough flexibility to adjust feature prioritization and delivery schedule as the project evolves</span>
5.  <span class="c3">Contract ensures open source solutions are evaluated when technology choices are made</span>
6.  <span class="c3">Contract specifies that software and data generated by third parties remains under our control, and can be reused and released to the public as appropriate and in accordance with the law</span>
7.  <span class="c3">Contract allows us to use tools, services, and hosting from vendors with a variety of pricing models, including fixed fees and variable models like “pay-for-what-you-use” services</span>
8.  <span class="c3">Contract specifies a warranty period where defects uncovered by the public are addressed by the vendor at no additional cost to the government</span>
9.  <span class="c3">Contract includes a transition of services period and transition-out plan</span>

### <span class="c3 c9">Key Questions</span>

*   <span class="c3">What is the scope of the project? What are the key deliverables?</span>

<span class="c3">Minimally: family registration and agency lookup.  Key deliverable is working software.</span>

*   <span class="c3">What are the milestones? How frequent are they?</span>

<span class="c3">Milestones:</span>

1.  <span class="c3">Document requirements.</span>
2.  <span class="c3">Scratch out design.</span>
3.  <span class="c3">Agree on toolsets.</span>
4.  <span class="c3">Update docs.</span>
5.  <span class="c3">Build working prototype.</span>
6.  <span class="c3">Deploy.</span>
7.  <span class="c3">Test.</span>
8.  <span class="c3">Iterate.</span>

*   <span class="c3">What are the performance metrics defined in the contract (e.g., response time, system uptime, time period to address priority issues)?</span>

###### <span class="c14">Guys, given our timeframe, let’s get this thing working.  AWS can scale depending on need.</span>

###### <span class="c14">PLAY 6</span>

## <span class="c3 c9">Assign one leader and hold that person accountable - Joe Puli</span>

### <span class="c3 c9">Checklist</span>

1.  <span class="c3">A product owner has been identified</span>
2.  <span class="c3">All stakeholders agree that the product owner has the authority to assign tasks and make decisions about features and technical implementation details</span>
3.  <span class="c3">The product owner has a product management background with technical experience to assess alternatives and weigh tradeoffs</span>
4.  <span class="c3">The product owner has a work plan that includes budget estimates and identifies funding sources</span>
5.  <span class="c3">The product owner has a strong relationship with the contracting officer</span>

### <span class="c3 c9">Key Questions</span>

*   <span class="c3">Who is the product owner?</span>

<span class="c3">Joe Puli.</span>

*   <span class="c3">What organizational changes have been made to ensure the product owner has sufficient authority over and support for the project?</span>

<span class="c3">Let’s give Joe a big raise, corner office, and an assistant.  </span>

*   <span class="c3">What does it take for the product owner to add or remove a feature from the service?</span>

###### <span class="c14"></span>

* * *

###### <span class="c14"></span>

###### <span class="c14">PLAY 7</span>

## <span class="c3 c9">Bring in experienced teams</span>

### <span class="c3 c9">Checklist</span>

1.  <span class="c3">Member(s) of the team have experience building popular, high-traffic digital services</span>
2.  <span class="c3">Member(s) of the team have experience designing mobile and web applications</span>
3.  <span class="c3">Member(s) of the team have experience using automated testing frameworks</span>
4.  <span class="c3">Member(s) of the team have experience with modern development and operations (DevOps) techniques like continuous integration and continuous deployment</span>
5.  <span class="c3">Member(s) of the team have experience securing digital services</span>
6.  <span class="c3">A Federal contracting officer is on the internal team if a third party will be used for development work</span>
7.  <span class="c3">A Federal budget officer is on the internal team or is a partner</span>
8.  <span class="c3">The appropriate privacy, civil liberties, and/or legal advisor for the department or agency is a partner</span>

###### <span class="c14"></span>

* * *

###### <span class="c14"></span>

###### <span class="c14">PLAY 8</span>

## <span class="c3 c9">Choose a modern technology stack</span>

### <span class="c3 c9">Checklist</span>

1.  <span class="c3">Choose software frameworks that are commonly used by private-sector companies creating similar services</span>
2.  <span class="c3">Whenever possible, ensure that software can be deployed on a variety of commodity hardware types</span>
3.  <span class="c3">Ensure that each project has clear, understandable instructions for setting up a local development environment, and that team members can be quickly added or removed from projects</span>
4.  <span class="c6">[Consider open source software solutions](https://www.google.com/url?q=http://www.whitehouse.gov/sites/default/files/omb/assets/egov_docs/memotociostechnologyneutrality.pdf&sa=D&ust=1465537928185000&usg=AFQjCNE3_3CNSBC2KBXT5NP3dopxPIueQA)</span><span class="c3"> at every layer of the stack</span>

### <span class="c3 c9">Key Questions</span>

*   <span class="c3">What is your development stack and why did you choose it?</span>
*   <span class="c3">Which databases are you using and why did you choose them?</span>
*   <span class="c3">How long does it take for a new team member to start developing?</span>

###### <span class="c14"></span>

* * *

###### <span class="c14"></span>

###### <span class="c14">PLAY 9</span>

## <span class="c3 c9">Deploy in a flexible hosting environment</span>

### <span class="c3 c9">Checklist</span>

1.  <span class="c3">Resources are provisioned on demand</span>
2.  <span class="c3">Resources scale based on real-time user demand</span>
3.  <span class="c3">Resources are provisioned through an API</span>
4.  <span class="c3">Resources are available in multiple regions</span>
5.  <span class="c3">We only pay for resources we use</span>
6.  <span class="c3">Static assets are served through a content delivery network</span>
7.  <span class="c3">Application is hosted on commodity hardware</span>

### <span class="c3 c9">Key Questions</span>

*   <span class="c3">Where is your service hosted?</span>
*   <span class="c3">What hardware does your service use to run?</span>
*   <span class="c3">What is the demand or usage pattern for your service?</span>
*   <span class="c3">What happens to your service when it experiences a surge in traffic or load?</span>
*   <span class="c3">How much capacity is available in your hosting environment?</span>
*   <span class="c3">How long does it take you to provision a new resource, like an application server?</span>
*   <span class="c3">How have you designed your service to scale based on demand?</span>
*   <span class="c3">How are you paying for your hosting infrastructure (e.g., by the minute, hourly, daily, monthly, fixed)?</span>
*   <span class="c3">Is your service hosted in multiple regions, availability zones, or data centers?</span>
*   <span class="c3">In the event of a catastrophic disaster to a datacenter, how long will it take to have the service operational?</span>
*   <span class="c3">What would be the impact of a prolonged downtime window?</span>
*   <span class="c3">What data redundancy do you have built into the system, and what would be the impact of a catastrophic data loss?</span>
*   <span class="c3">How often do you need to contact a person from your hosting provider to get resources or to fix an issue?</span>

###### <span class="c14"></span>

* * *

###### <span class="c14"></span>

###### <span class="c14">PLAY 10</span>

## <span class="c3 c9">Automate testing and deployments</span>

### <span class="c3 c9">Checklist</span>

1.  <span class="c3">Create automated tests that verify all user-facing functionality</span>
2.  <span class="c3">Create unit and integration tests to verify modules and components</span>
3.  <span class="c3">Run tests automatically as part of the build process</span>
4.  <span class="c3">Perform deployments automatically with deployment scripts, continuous delivery services, or similar techniques</span>
5.  <span class="c3">Conduct load and performance tests at regular intervals, including before public launch</span>

### <span class="c3 c9">Key Questions</span>

*   <span class="c3">What percentage of the code base is covered by automated tests?</span>
*   <span class="c3">How long does it take to build, test, and deploy a typical bug fix?</span>
*   <span class="c3">How long does it take to build, test, and deploy a new feature into production?</span>
*   <span class="c3">How frequently are builds created?</span>
*   <span class="c3">What test tools are used?</span>
*   <span class="c3">Which deployment automation or continuous integration tools are used?</span>
*   <span class="c3">What is the estimated maximum number of concurrent users who will want to use the system?</span>
*   <span class="c3">How many simultaneous users could the system handle, according to the most recent capacity test?</span>
*   <span class="c3">How does the service perform when you exceed the expected target usage volume? Does it degrade gracefully or catastrophically?</span>
*   <span class="c3">What is your scaling strategy when demand increases suddenly?</span>

###### <span class="c14"></span>

* * *

###### <span class="c14">PLAY 11</span>

## <span class="c3 c9">Manage security and privacy through reusable processes</span>

### <span class="c3 c9">Checklist</span>

1.  <span class="c3">Contact the appropriate privacy or legal officer of the department or agency to determine whether a System of Records Notice (SORN), Privacy Impact Assessment, or other review should be conducted</span>
2.  <span class="c3">Determine, in consultation with a records officer, what data is collected and why, how it is used or shared, how it is stored and secured, and how long it is kept</span>
3.  <span class="c3">Determine, in consultation with a privacy specialist, whether and how users are notified about how personal information is collected and used, including whether a privacy policy is needed and where it should appear, and how users will be notified in the event of a security breach</span>
4.  <span class="c3">Consider whether the user should be able to access, delete, or remove their information from the service</span>
5.  <span class="c3">“Pre-certify” the hosting infrastructure used for the project using FedRAMP</span>
6.  <span class="c3">Use deployment scripts to ensure configuration of production environment remains consistent and controllable</span>

### <span class="c3 c9">Key Questions</span>

*   <span class="c3">Does the service collect personal information from the user? How is the user notified of this collection?</span>
*   <span class="c3">Does it collect more information than necessary? Could the data be used in ways an average user wouldn’t expect?</span>
*   <span class="c3">How does a user access, correct, delete, or remove personal information?</span>
*   <span class="c3">Will any of the personal information stored in the system be shared with other services, people, or partners?</span>
*   <span class="c3">How and how often is the service tested for security vulnerabilities?</span>
*   <span class="c3">How can someone from the public report a security issue?</span>

###### <span class="c14"></span>

###### <span class="c14"></span>

* * *

###### <span class="c14"></span>

###### <span class="c14">P</span><span class="c14">LAY 12</span>

## <span class="c3 c9">Use data to drive decisions</span>

<span class="c3 c9">Checklist</span>

1.  <span class="c3">Monitor system-level resource utilization in real time</span>
2.  <span class="c3">Monitor system performance in real-time (e.g. response time, latency, throughput, and error rates)</span>
3.  <span class="c3">Ensure monitoring can measure median, 95th percentile, and 98th percentile performance</span>
4.  <span class="c3">Create automated alerts based on this monitoring</span>
5.  <span class="c3">Track concurrent users in real-time, and monitor user behaviors in the aggregate to determine how well the service meets user needs</span>
6.  <span class="c3">Publish metrics internally</span>
7.  <span class="c3">Publish metrics externally</span>
8.  <span class="c3">Use an experimentation tool that supports multivariate testing in production</span>

### <span class="c3 c9">Key Questions</span>

*   <span class="c3">What are the key metrics for the service?</span>
*   <span class="c3">How have these metrics performed over the life of the service?</span>
*   <span class="c3">Which system monitoring tools are in place?</span>
*   <span class="c3">What is the targeted average response time for your service? What percent of requests take more than 1 second, 2 seconds, 4 seconds, and 8 seconds?</span>
*   <span class="c3">What is the average response time and percentile breakdown (percent of requests taking more than 1s, 2s, 4s, and 8s) for the top 10 transactions?</span>
*   <span class="c3">What is the volume of each of your service’s top 10 transactions? What is the percentage of transactions started vs. completed?</span>
*   <span class="c3">What is your service’s monthly uptime target?</span>
*   <span class="c3">What is your service’s monthly uptime percentage, including scheduled maintenance? Excluding scheduled maintenance?</span>
*   <span class="c3">How does your team receive automated alerts when incidents occur?</span>
*   <span class="c3">How does your team respond to incidents? What is your post-mortem process?</span>
*   <span class="c3">Which tools are in place to measure user behavior?</span>
*   <span class="c3">What tools or technologies are used for A/B testing?</span>
*   <span class="c3">How do you measure customer satisfaction?</span>

###### <span class="c14"></span>

###### <span class="c14">PLAY 13</span>

## <span class="c3 c9">Default to open</span>

### <span class="c3 c9">Checklist</span>

1.  <span class="c3">Offer users a mechanism to report bugs and issues, and be responsive to these reports</span>
2.  <span class="c3">Provide datasets to the public, in their entirety, through bulk downloads and APIs (application programming interfaces)</span>
3.  <span class="c3">Ensure that data from the service is explicitly in the public domain, and that rights are waived globally via an international public domain dedication, such as the “Creative Commons Zero” waiver</span>
4.  <span class="c3">Catalog data in the agency’s enterprise data inventory and add any public datasets to the agency’s public data listing</span>
5.  <span class="c3">Ensure that we maintain the rights to all data developed by third parties in a manner that is releasable and reusable at no cost to the public</span>
6.  <span class="c3">Ensure that we maintain contractual rights to all custom software developed by third parties in a manner that is publishable and reusable at no cost</span>
7.  <span class="c3">When appropriate, create an API for third parties and internal users to interact with the service directly</span>
8.  <span class="c3">When appropriate, publish source code of projects or components online</span>
9.  <span class="c3">When appropriate, share your development process and progress publicly</span>

### <span class="c3 c9">Key Questions</span>

*   <span class="c3">How are you collecting user feedback for bugs and issues?</span>
*   <span class="c3">If there is an API, what capabilities does it provide? Who uses it? How is it documented?</span>
*   <span class="c3">If the codebase has not been released under an open source license, explain why.</span>
*   <span class="c3">What components are made available to the public as open source?</span>
*   <span class="c3">What datasets are made available to the public?</span>

<span></span>