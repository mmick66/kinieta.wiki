`aView.move(to: ["x": 300], during: 1.0).easeInOut() // this needs to run first,`
    `.move(to: ["x": 200], during: 1.0).easeInOut() // then this...`
    `.move(to: ["a": 0], during: 0.2).easeOut()     // ...parallel with this!`
    `.parallel()`
