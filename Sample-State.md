```js
{
   entities: {
      users: {
         1: {
            id: 1,
            username: "will",
            email: "will_heller@gmail.com"
         },
         2: {
            id: 2,
            username: "jeananne"
            email: "jean.anne.brennan@yahoo.com"
         }
      },
      categories: {
         1: {
            id: 1,
            category: "Jewelry & Accessories"
         },
         2: {
            id: 2,
            category: "Clothing & Shoes"
         },
         3: {
            id: 3,
            category: "Toys & Entertainment"
         },
         4: {
            id: 4,
            category: "Art & Collectibles"
      },
      products: {
         1: {
            id: 1,
            userId: 2,
            category_id: 1,
            title: "Silver Glitter Dangle Earrings",
            description: "Beautiful earrings, Length: 3", Handmade item, Made to order",
            price: 9.00,
            quantity: 10,
            imageUrl: "silver_earrings.jpg"
         },
         2: {
            id: 2,
            userId: 1,
            categoryId: 3,
            title: "Printed Alphabet Wood Tracing Board",
            description: "Handmade item, Made to order, Available in Maple, Tried and True Wood Finish",
            price: 30.00,
            quantity: 5,
            imageUrl: "printed_alphabet_wood.jpg"
         },
         3: {
            id: 3
            userId: 2
            categoryId: 1
            title: "Mediterranean Coral Bracelet"
            description: Handmade item, Made to order, Sardinian red coral, Gold Filled, Sterling Silver, Bracelet width: 4 Millimeters,
            price: 27.00,
            quantity: 1,
            imageUrl: "beaded_coral_bracelet.jpg"
         }
         4: {
            id: 4,
            userId: 2
            categoryId: 2,
            title: "Men's Nature T-shirt",
            description: Made to order, In The Pines T-shirt Men's Graphic tee, very soft and hand printed with eco-friendly ink",
            price: 18.00,
            quantity: 10,
            imageUrl: "nature_tshirt.jpg"
         }
         5: {
            id: 5,
            userId: 1,
            categoryId: 4,
            title: "Custom Pet Portrait",
            description: "Handmade item. watercolor on watercolor paper. Height: 8 Inches, Width: 10 Inches.",
            price: 32.00,
            quantity: 25,
            imageUrl: "custom_pet_portrait.jpg"
         }
         6: {
            id: 6,
            userId: 2,
            categoryId: 3,
            title: "Handmade bunny rabbit",
            description: "Small handmade bunny rabbit. Perfect addition to your toddlers Easter basket. Washable cotton fabric.",
            price: 25.00,
            quantity: 10,
            imageUrl: "handmade_bunny_rabbit"
         }
      },
      reviews: {
         1: {
            id: 1,
            reviewerId: 1,
            productId: 2,
            review: "Beautiful piece and good quality",
            rating: 5
         },
         2: {
            id: 2,
            reviewerId: 2,
            productId: 1,
            review: "Good craftmanship",
            rating: 5
         },
         3: {
            id: 3,
            reviewerId: 2,
            productId: 4,
            review: "I was expecting a softer fabric. The screen print is almost centered, not to the right like the picture.",
            rating: 3
         }
      },
      cart: {
         1: {
            id: 1,
            userId: 2
         },
         2: {
            id: 2,
            userId: 1
         },
         3: {
            id: 3,
            userId: 2
         }
      },
      cart_items: {
         1: {
            id: 1,
            cartId: 1,
            productId: 4,
            quantity: 1,
            totalPrice: 18.00
         },
         2: {
            id: 2,
            cartId: 1,
            productId: 6,
            quantity: 2,
            totalPrice: 50.00
         }
      }
   },
   ui: {
    loading: true/false
   },
   errors: {
     login: ["Incorrect username/password combination"],
     productForm: ["Product title cannot be blank"],
   },
   session: { currentUserId: 2 }
}