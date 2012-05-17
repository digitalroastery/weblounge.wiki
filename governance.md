# Weblounge Development Process

Having had the chance to work on open source software projects for some time now, it becomes obvious that the success of a project is heavily based on the project governance model and wether the implied processes are respected and thouroughly implemented by the community.

The governance model chosen for Weblounge is directly derived from the model used by the [Apache Software Foundation](http://www.apache.org). There, it has been implemented dozens of times, leading to many successful open source projects with healthy communities.

## <a id="roles"></a>Roles and Responsibilites

The roles and responsibilities that people can assume in the project are based on merit. Everybody can help no matter what their role. Those who have been long term or valuable contributors to the project obtain the right to vote and commit directly to the source repository.

### <a id="users"></a>Users
Users are the people who use the products of the Project. People in this role are not contributing code, but they are using the products, reporting bugs, making feature requests, and such. This is by far the most important category of people as, without users, there is no reason for the Project.

When a user starts to contribute code or documentation patches, he or she becomes a Contributor.

### <a id="contributors"></a>Contributors

Contributors are the people who write code or documentation patches or contribute positively to the project in other ways. A volunteer's contribution is always recognized. In source code, all volunteers who contribute to a source file may add their name to the list of authors for that file.

### <a id="committers"></a>Committers

Contributors who add frequent and valuable contributions to a subproject of the Project can have their status promoted to that of a "Committer" for that subproject. A Committer has write access to the source code repository and gains voting rights allowing them to affect the future of the subproject.

In order for a Contributor to become a Committer, another Committer can nominate that Contributor or the Contributor can ask for it.

Once a Contributor is nominated, all of the Committers for a subproject will vote. If there are at least 3 positive votes and no negative votes, the Contributor is converted into a Committer and given write access to the source code repository for that subproject.

At times, Committers may go inactive for a variety of reasons. A Committer that has been inactive for 6 months or more may lose their status as a Committer. Getting access back is as simple as re-requesting it on the project's Developer mailing list.

A list of the project Committers can be found in the [project credits](Credits#committers).

## <a id="pmc"></a>Project Management Committee

Committers who frequently participate with valuable contributions may have their status promoted to that of a "Project Management Committee Member".

This committee is the official managing body of the Project and is responsible for setting overall project direction. In order to become a Member, someone on the PMC must nominate the Committer. The individual may then be approved with a 3/4 majority of the PMC.

A list of the committee members can be found in the [project credits](Credits#pmc).

###  <a id="decisionmaking"></a>Decision Making

First of all, decisions are to be made on the respective list **only** and should not be made offline, in irc or anywhere else. Only on list can they be followed by all of the list members regardless of their current online status and only on list are they archived and comprehensible.

All [Contributors](#contributors) are encouraged to participate in decisions, but the decision itself is made by those that have [Committer](#committers) status in the Project. In other words, the Project is a "Minimum Threshold Meritocracy".

Any subscriber to the list may vote on any issue or action item. However, the only binding votes are those cast by a Committer. If the vote is about a change to the source code or documentation and the primary uthor is a Contributor and not a Committer, the primary author of whatis being changed may also cast a binding vote on that issue.

The act of voting carries certain obligations. Voting members are not only stating their opinion, they are also agreeing to help do the work.

Each vote can be made in one of three flavors:

* **+1** "Yes," "Agree," or "the action should be performed." On some issues this is only binding if the voter has tested the action on their own system(s).

* **+/-0** "Abstain," "no opinion". An abstention may have detrimental effects if too many people abstain.

* **-1** "No." On issues where consensus is required, this vote counts as a **veto**. All vetos must contain an explanation of why the veto is appropriate. Vetos with no explanation are void. Vetos can not be overruled. If you disagree with the veto, you should lobby the person who cast the veto. Voters intending to veto an action item should make their opinions known to the group immediately so that the problem can be remedied as early as possible.
 
An action requiring consensus approval must receive at least 3 binding +1 votes and no binding vetos. An action requiring majority approval must receive at least 3 binding +1 votes and more +1 votes than -1 votes. All other action items are considered to have lazy approval until somebody votes -1, after which point they are decided by either consensus or majority vote, depending on the type of action item.


### Action Items

All decisions revolve around "Action Items." Action Items consist of the following:

* **Long Term Plans** Long term plans are simply announcements that group members are working on particular issues related to the Project. These are not voted on, but Committers who do not agree with a particular plan, or think that an alternative plan would be better, are obligated to inform the group of their feelings.

* **Short Term Plans** Short term plans are announcements that a volunteer is working on a particular set of documentation or code files with the implication that other volunteers should avoid them or try to coordinate their changes.

* **Release Plan** A release plan is used to keep all volunteers aware of when a release is desired, who will be the release manager, when the repository will be frozen to create a release, and other assorted information to keep volunteers from tripping over each other. Lazy majority decides each issue in a release plan.

* **Release Testing** After a new release is built, it must be tested before being released to the public. Majority approval is required before the release can be made. Once a release is approved by the Committers, the Project Management Committee can authorize its distribution on behalf of the Foundation.

* **Showstoppers** Showstoppers are issues that require a fix be in place before the next public release. They are listed in the status file in order to focus special attention on these problems. An issue becomes a showstopper when it is listed as such in the status file and remains so by lazy consensus.

* **Product Changes** Changes to the products of the Project, including code and documentation, will appear as action items in the status file. All product changes to the currently active repository are subject to lazy consensus.