# React Component Hierarchy with Wireframes

## App
* `Root`
   * `App`
      * `WelcomePage`
      * `MainPage`
          * `Sidebar`
          * `ChatBox`

***

## `WelcomePage`

Users will be directed to WelcomePage if not logged in.

Routes: `/#/home`
Components:
* `NavbarContainer`
* `BodyContainer`
* `Footer`
  * `FooterNavbar` + `FooterTerms`

![](https://image.ibb.co/i6jDXo/Screen_Shot_2018_06_05_at_3_18_59_PM.png)

***

## Session
* `SessionFormContainer` + `SessionForm`
   * Route:`/#/login` and `/#/signup`
   * State: `errors.login` and `errors.signup`

![](https://image.ibb.co/dKaWJT/Screen_Shot_2018_06_05_at_3_09_40_PM.png)

*** 

## MainPage

After logging in, users will be directed to # general channel. 

* Route: `/#/channels/:channelId`
* Components:
    * `SidebarContainer`
    * `ChatBoxContainer`

![](https://image.ibb.co/gU2iv8/Screen_Shot_2018_06_04_at_1_07_49_AM.png)
![](https://image.ibb.co/jOh2No/Screen_Shot_2018_06_04_at_3_02_24_AM.png)

*** 

## Sidebar
* `SidebarContainer` + `Sidebar`
* State: `teams`, `channels`, `directs`, `directMembers`, `users[:id]`
* Components: 
   * `TeamIndexContainer`+ `TeamIndex` 
      * State: `teams`
      * Components:
         * `TeamIndexItem`
            * State: `teams[:id]`

  * `SidebarHeader`
     * State: `teams[:id]`, `users[:id]` (retrieving team's name and current user's username)

  * `ChannelIndexContainer` + `ChannelIndex`
     * State: `channels`
     * Components:
        * `ChannelIndexItem`
           * State: `channels[:id]` (retrieving channel's name)

  * `DirectIndexContainer` + `DirectIndex`
     * State: `directs`
     * Components:
        * `DirectIndexItem`
           * State: `directs[:id]`, `directs_members[:id]`

![sidebar](https://image.ibb.co/nLzwyT/Screen_Shot_2018_06_04_at_12_18_42_AM.png)

***

## Chatbox
* `ChatboxContainer`
* Routes: `/#/channels/:channelId` and `/#/directs/:directId`
* State: `channels[:id]`, `directs[:id]`, `channelMembers`, `directMembers`
* Components:
   * `ChatboxHeader`
   * `MessageIndexContainer` + `MessageIndex`
      * State: `channelMessages`, `directMessages`
      * Components:
         * `MessageIndexItem`
            * State: `messages[:id]`
   * `MessageForm`
   * `MemberIndexContainer` + `MemberIndex`
      * State: `ChannelMembers`, `directMembers`
      * Components:
         * `MemberIndexItem`
            * State: `ChannelMembers[:id]`, `directMembers[:id]`

![ChatboxContainer](https://image.ibb.co/fz11F8/Screen_Shot_2018_06_04_at_2_19_20_AM.png)

**Chatbox with `MemberIndex` expanded**

![memberlist](https://image.ibb.co/ifsQa8/Screen_Shot_2018_06_04_at_2_16_18_AM.png)
 
***

## Create a New Channel
* `ChannelFormContainer` + `ChannelForm`
* Routes: `/#/channels/new`

![ChannelForm](https://image.ibb.co/ivuG2o/Screen_Shot_2018_06_05_at_1_17_11_PM.png)

***

## Browse and Join Channels
* `BrowseChannel`
* Route: `/#/channels`
* State: `channels`
* Components:
   * `JoinableIndexContainer` + `JoinableIndex`
      * State: `channels`
      * Components:
         * `JoinableIndexItem`
            * State: `channels[:id]`
   * `JoinedIndexContainer` + `JoinedIndex`
      * State: `channels`
      * Components:
         * `JoinedIndexItem`
            * State: `channels[:id]`
   
![Browse channels](https://image.ibb.co/cyWhQ8/Screen_Shot_2018_06_05_at_2_16_23_PM.png)

***

## Search Existing or Create New Direct Conversations
List existing conversations and all other members within the team to create a new conversation
* `BrowseDirect`
* Route: `/#/directs/new`
* State: `directs`
* Components:
   * `ExistingDirectIndexContainer` + `ExistingDirectIndex`
      * State: `directs`
      * Compoents: 
         * `ExistingDirectIndexItem`
            * State: `directs[:id]
   * `TeamMemberIndexContainer` + `TeamMemberIndex`
      * State: `teamMembers`
      * Components:
         * `TeamMemberIndexItem`
            * State: `teamMembers[:id]`

![search DM](https://image.ibb.co/i4qHQ8/Screen_Shot_2018_06_05_at_2_49_06_PM.png)