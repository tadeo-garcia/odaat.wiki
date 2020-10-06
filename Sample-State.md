- entities: {<br/>
  - users: {<br/>
 ```
  1: {
      id: 1,
      username: happytobehere,
      zipcode: 75214,
      password: password,
      sponsor: true,
      sponsee: false,
      picture: picture.jpg,
      bio: 10 years sober, love the outdoors
     },
  2: {
      id: 2,
      username: barrie,
      zipcode: 75214,
      password: password,
      sponsor: false,
      sponsee: false,
      picture: picture.jpg,
      bio: 1 year sober, looking for a homegroup
     },
  3: {
      id: 3,
      username: someoldperson,
      zipcode: 75214,
      password: password,
      sponsor: true,
      sponsee: false,
      picture: picture.jpg,
      bio: 5 years sober, looking to sponsor someone
     },
```
}
  - meetings: {
```
  1: {
      id: 1,
      host_id: 1
      title: "New roots meeting in the park!",
      description: "Meeting for anyone with a desire to stop drinking, newcomers welcome!",
      location: "Clyde Warren Park",
      date: 10/10/20,
      time: 6 PM,
      virtual: false,
      zoom_id: null,
     },
  2: {
      id: 2,
      host_id: 3,
      title: "Online meeting for afterwork! Newcomers welcome!",
      description: "Meeting for anyone who works late!",
      location: "Cyberspace!",
      date: 10/14/20,
      time: 9 PM,
      virtual: true,
      zoom_id: 555xyz,
     },
  
```

 
  - sessions {
```
  1: {
      id: 1,
      username: happytobehere,
     },
  2: {
      id: 2,
      barrie: Jonny
}