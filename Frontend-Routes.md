### Frontend Components

* `Root`

+ `App`
    
    * `/` => Splash Page
    
        + `NavBar`

        + `Main`

            - `GreetingMessage` => Welcome message overlay

            - `BackgroundImage` => Welcome message overlay
     
    + `/client` => Main

        - `User` => User #show page

            - `MessageBoard` => Window to the selected channel

        + `SideBar`

            - `SideBarHeader` => Dropdown menu with account info and log out button

            - `ChannelsIndex` => List of Channels rendered in SideBar

            - `DirectMessagesIndex` => List of Direct Messages rendered in SideBar

        + `SearchBar`   

    - `/logIn` => Create new session form
     
    - `/signUp` => Create new user form

    - `ModalForm` => Create new channel or directMessage 