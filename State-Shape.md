# Slices of State
## Overall Shape
    
    {
      user: {},
      session: {},
      spots: {},
      reviews: {},
    }

## Session Slice of State (When Logged In)
    
    session: {
         user: {
           id:
           email:
           username:
           firstName:
           lastName:
           createdAt:
           updatedAt:


         },
    }

## Spots Slice of State
    
    spots: {
      ':id': {
           id:,
           ownerId:
           address:
           city:
           state:
           country:
           lat:
           lng:
           name:
           description:
           price:
           createdAt:
           updatedAt:
           avgRatn:
},
      current: {},
      user: {},
    }

## Reviews

    reviews: {
      rating: {},
      reviewer first name: {},
      reviewed month and year: {},
      text: {},
    }

## User Slice of State

    user: {}

 