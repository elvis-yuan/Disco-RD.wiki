```js

{  
  entities: {  
    users: {  
      231: {  
        id: 231,  
        alias: 'Dannis',  
        user_icon: "https://visualpharm.com/assets/365/Discord-595b40b65ba036ed117d1344.svg", //default  
        joined_servers: [11, 13],
        authored_messages: [25],
        friends: [72, 33]
      },  
      72: {  
        id: 72,  
        alias: "BobTheBuilder",  
        user_icon: "https://visualpharm.com/assets/365/Discord-595b40b65ba036ed117d1344.svg", //default  
        joined_servers: [11, 13],
        authored_messages: [127],
        friends: [231, 33]
      },  
      33: {  
        id: 33,  
        alias: 'BrianTheBrain',  
        user_icon: "https://visualpharm.com/assets/365/Discord-595b40b65ba036ed117d1344.svg", //default 
        joined_servers: [11, 13],
        authored_messages: [26, 66],
        friends: [231, 72]
      }  
    },  
    servers: {  
      11: {  
        id: 11,  
        title: 'App Academy',  
        channels: [1, 2, 3],  
        connected_users: [231, 72, 33],
        icon_url: "https://cdn.pixabay.com/photo/2015/10/01/16/43/toucan-967334_960_720.jpg"         
      },
      13: {
        id: 13,
        title: 'Free Us',
        channels: [5, 6, 7],  
        connected_users: [231, 72, 33],
        icon_url: "https://cdn.pixabay.com/photo/2015/10/01/16/43/toucan-967334_960_720.jpg"
      }
    },
    channels: {
      1: {
        id: 1,
        server_id: 1,
        title: "Adams Circle",
        messages: [25, 26],
      },
      2: {
        id: 2,
        server_id: 1,
        title: "Lunch Time",
        messages: [127]
      },
      3: {
        id: 3,
        server_id: 1,
        title: "Im Lost",
        messages: [66]
      },
      5: {
        id: 5,
        server_id: 2,
        title: "FigVaper",
        messages: []
      },
      6: {
        id: 6,
        server_id: 2,
        title: "SuperProps",
        messages: []
      },
      7: {
        id: 7,
        server_id: 2,
        title: "getElementById",
        messages: []
      },
    },
    messages: {
      25: {
        id: 25,
        body: "Whats up guys",
        user_id: 231,
        created_at: //time
      },
      26: {
        id: 26,
        body: "Hello friend",
        user_id: 33,
        created_at: //time
      },
      66: {
        id: 1,
        body: "Anyone else lost from todays lecture?",
        user_id: 33,
        created_at: //time
      },
      127: {
        id: 127,
        body: "Whats for lunch today?",
        user_id: 72,
        created_at: //time
      }
    }
  },
  ui: {
    loading: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"]
  },
  session: { currentUserId: 231 }
}