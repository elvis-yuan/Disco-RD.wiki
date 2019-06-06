```js

{  
  entities: {  
    users: {  
      231: {  
        id: 231,  
        username: 'Dannis',  
        user_icon: "https://visualpharm.com/assets/365/Discord-595b40b65ba036ed117d1344.svg", //default  
      },  
      72: {  
        username: 'Elax'
        id: 72,  
        user_icon: "https://visualpharm.com/assets/365/Discord-595b40b65ba036ed117d1344.svg", //default  
      },  
      33: {  
        username: 'Snorelax'
        id: 33,  
        user_icon: "https://visualpharm.com/assets/365/Discord-595b40b65ba036ed117d1344.svg", //default 
      }  
    },  
    servers: {  
      11: {  
        id: 11,  
        title: 'App Academy',  
        channel_ids: [1, 2, 3],  
        connected_user_ids: [231, 72, 33],
        invitation_code: "xqn0HeM"
        icon_url: "https://cdn.pixabay.com/photo/2015/10/01/16/43/toucan-967334_960_720.jpg"         
      },
      13: {
        id: 13,
        title: 'Free Us',
        channel_ids: [5, 6, 7],  
        connected_user_ids: [231, 72, 33],
        invitation_code: "2H1eSxl"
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
        message_ids: [127]
      },
      3: {
        id: 3,
        server_id: 1,
        title: "Im Lost",
        message_ids: [66]
      },
      5: {
        id: 5,
        server_id: 2,
        title: "FigVaper",
        message_ids: []
      },
      6: {
        id: 6,
        server_id: 2,
        title: "SuperProps",
        message_ids: []
      },
      7: {
        id: 7,
        server_id: 2,
        title: "getElementById",
        message_ids: []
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
    modal: null,
    channel: null
  },
  errors: {
    channel: [],
    server: [],
    session: []
  },
  session: { currentUserId: 231, prevUserId: null }
}