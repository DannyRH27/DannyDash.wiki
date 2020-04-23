```{
 entities: {
   users: {
     1: {
       id: 1,
       username: dannyRH27,
       email: 'drh@gmail.com'
     },
     2: {
       id: 2,
       username: codingGod88,
       email: 'gpark@gmail.com'
     },
     3: {
       id: 3,
       username: texasForever29,
       email: 'tjmcC@gmail.com'
     }
   },
   stores: {
     1: {
       id: 1,
       name: 'Wok & Go',
       address: '2700 24th St, San Francisco, CA 94110',
       hours: 'LUNCH Monday - Friday 11:30AM - 2:30PM, DINNER Monday - Wednesday 5:30PM-10:00PM, Thursday 5:30PM- 
       11:00PM, Friday & Saturday 5:00PM-11:30PM, Sunday 5:00PM-10:00PM',
       description: 'Masaharu Morimoto’s serene oasis sets an ambitious standard for modern Japanese cooking. The 
       world-renowned chef showcases his exhilarating interpretations in a breathtaking space built as a respite 
       from non-stop New York City.',
       status: active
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
}```