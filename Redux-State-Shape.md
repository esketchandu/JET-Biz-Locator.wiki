# Example Redux State

```javascript
{
  session: {
    currentUser: {
      id: 1,
      username: "demo_user",
      email: "demo@yelpclone.com",
      profile_picture: "url_to_image.jpg"
    },
    errors: []
  },
  users: {
    1: {
      id: 1,
      username: "demo_user",
      email: "demo@yelpclone.com",
      join_date: "2023-01-15",
      review_count: 42,
      profile_picture: "url_to_image.jpg"
    },
    2: {
      id: 2,
      username: "food_critic",
      email: "critic@example.com",
      join_date: "2022-11-03",
      review_count: 128,
      profile_picture: "url_to_critic_image.jpg"
    }
  },
  businesses: {
    1: {
      id: 1,
      name: "Tasty Burgers",
      description: "Best burgers in town since 1995",
      address: "123 Main St",
      city: "San Francisco",
      state: "CA",
      zip_code: "94105",
      phone: "(415) 555-1234",
      website: "www.tastyburgers.com",
      hours: {
        mon: "11:00 AM - 10:00 PM",
        tue: "11:00 AM - 10:00 PM",
        wed: "11:00 AM - 10:00 PM",
        thu: "11:00 AM - 10:00 PM",
        fri: "11:00 AM - 11:00 PM",
        sat: "10:00 AM - 11:00 PM",
        sun: "10:00 AM - 9:00 PM"
      },
      price_range: "$$",
      category_ids: [1, 3],
      review_ids: [1, 3, 5],
      average_rating: 4.5,
      photo_urls: ["url1.jpg", "url2.jpg"]
    },
    2: {
      id: 2,
      name: "Pizza Heaven",
      description: "Authentic Italian pizza with local ingredients",
      address: "456 Oak Ave",
      city: "San Francisco",
      state: "CA",
      zip_code: "94110",
      phone: "(415) 555-5678",
      website: "www.pizzaheaven.com",
      hours: {
        mon: "4:00 PM - 10:00 PM",
        tue: "4:00 PM - 10:00 PM",
        wed: "4:00 PM - 10:00 PM",
        thu: "4:00 PM - 10:00 PM",
        fri: "4:00 PM - 11:00 PM",
        sat: "12:00 PM - 11:00 PM",
        sun: "12:00 PM - 9:00 PM"
      },
      price_range: "$$$",
      category_ids: [2, 4],
      review_ids: [2, 4],
      average_rating: 4.8,
      photo_urls: ["url3.jpg", "url4.jpg"]
    }
  },
  categories: {
    1: {
      id: 1,
      name: "Burgers",
      icon: "burger_icon_url"
    },
    2: {
      id: 2,
      name: "Pizza",
      icon: "pizza_icon_url"
    },
    3: {
      id: 3,
      name: "American",
      icon: "american_icon_url"
    },
    4: {
      id: 4,
      name: "Italian",
      icon: "italian_icon_url"
    }
  },
  reviews: {
    1: {
      id: 1,
      user_id: 1,
      business_id: 1,
      rating: 5,
      content: "Absolutely amazing burgers! The service was great too.",
      date: "2023-05-15",
      useful_count: 12,
      funny_count: 2,
      cool_count: 5
    },
    2: {
      id: 2,
      user_id: 2,
      business_id: 2,
      rating: 4,
      content: "Great pizza, but a bit pricey for what you get.",
      date: "2023-06-02",
      useful_count: 8,
      funny_count: 0,
      cool_count: 3
    },
    3: {
      id: 3,
      user_id: 2,
      business_id: 1,
      rating: 4,
      content: "Consistently good quality. My go-to burger place.",
      date: "2023-04-20",
      useful_count: 15,
      funny_count: 1,
      cool_count: 7
    },
    4: {
      id: 4,
      user_id: 1,
      business_id: 2,
      rating: 5,
      content: "The best pizza I've had outside of Italy!",
      date: "2023-06-10",
      useful_count: 20,
      funny_count: 3,
      cool_count: 10
    },
    5: {
      id: 5,
      user_id: 1,
      business_id: 1,
      rating: 4,
      content: "Love their milkshakes to go with the burgers.",
      date: "2023-03-05",
      useful_count: 5,
      funny_count: 0,
      cool_count: 2
    }
  },
  ui: {
    filters: {
      category: null,
      price_range: null,
      rating: null,
      search_term: ""
    },
    currentPage: "businessIndex",
    loading: false
  },
  errors: {
    session: [],
    businessForm: [],
    reviewForm: []
  }
}
```