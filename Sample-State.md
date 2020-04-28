```javascript {
 entities: {
   users: {
     1: {
       id: 1,
       fname: Danny,
       lname: Huang,
       email: 'drh@gmail.com',
       country: '+1(US)'
       phone_number: '8581239424'
       address: 1234 Cool St., San Francisco 94110
     },
     2: {
       id: 2,
       fname: Glen,
       lname: Park,
       email: 'gpark@gmail.com',
       country: '+1(US),
       phone_number: '9494238483',
       address: 4321 Cool St., San Francisco 94110
     },
     3: {
       id: 3,
       fname: TJ,
       lname: McCabe,
       email: 'tjmcC@gmail.com',
       country: '+1(US),
       phone_number: '4089283231',
       address: 9876 Cool St., San Francisco 94110
     }
   },
   stores: {
     1: {
       id: 1,
       name: 'Wok & Go',
       address: '2700 24th St, San Francisco, CA 94110',
       hours: 'LUNCH Monday - Friday 11:30AM - 2:30PM, DINNER Monday - Wednesday 5:30PM-10:00PM, Thursday 5:30PM- 
       11:00PM, Friday & Saturday 5:00PM-11:30PM, Sunday 5:00PM-10:00PM',
       description: 'Humble eatery serving traditional Chinese cuisine.',
       status: active,
       coordinate: (37.780079, -122.420158)
     }
   },
   carts: { 
     1: {
       id: 1,
       contents: {
           'Salt & Pepper Wings': [2, 2500],
           'Century Egg Porridge': [1, 675],
           'Peking Duck': [1, 3000]
       },
       status: pending,
       customerId: 1,
       storeId: 1
       body: 'It's my restaurant, food is perfect!  However, I might have to fire some waiters...'
     }
   },
   menus: {
     1: {
       id: 1,
       title: 'Popular Items',
       items: {
           'Salt & Pepper Wings': ['Awesome salt & pepper wings. Perfect with sodypops.', 1250,],
           'Century Egg Porridge': ['Nourishing for the soul. Guaranteed to make you code better.', 675],
           'Peking Duck': ['Thin slices of tender, roasted duck meat', 3000]
       },
       rank: 2,
       storeId: 1
     }
   },
   items: {
     1: {
       id: 1,
       name: 'Salt & Pepper Wings',
       price: 1250,
       storeId: 1
     }
   },
   categories: {
     1: {
       id: 1,
       categoryTitle: 'Chinese'
     }
   },
   reviews: {
     1: {
       id: 1,
       userId: 2,
       storeId: 1,
       rating: 3,
       content: 'This place is ALRIGHT, my wife makes it better.'
     }
   }
  },

  ui: {
  loading: true/false
  },

  errors: {
      login: ["Unable to log in with provided credentials."],
  },

  session: {
  currentUserId: 1
  }
}