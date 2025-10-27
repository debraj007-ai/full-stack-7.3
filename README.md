const mongoose = require("mongoose");

//  Connect to MongoDB
mongoose.connect("mongodb://127.0.0.1:27017/ecommerceDB", {
  useNewUrlParser: true,
  useUnifiedTopology: true,
})
.then(() => console.log("MongoDB Connected"))
.catch(err => console.error(err));

// Define Schema with Nested Documents
const variantSchema = new mongoose.Schema({
  color: String,
  size: String,
  stock: Number,
});

const productSchema = new mongoose.Schema({
  name: String,
  price: Number,
  category: String,
  variants: [variantSchema],
});

const Product = mongoose.model("Product", productSchema);

//  Insert Sample Products
const run = async () => {
  await Product.deleteMany(); // clear old data

  await Product.insertMany([
    {
      name: "T-Shirt",
      price: 20,
      category: "Clothing",
      variants: [
        { color: "Red", size: "M", stock: 50 },
        { color: "Blue", size: "L", stock: 30 },
      ],
    },
    {
      name: "Sneakers",
      price: 80,
      category: "Footwear",
      variants: [
        { color: "White", size: "9", stock: 15 },
        { color: "Black", size: "10", stock: 25 },
      ],
    },
  ]);

  console.log("Sample products inserted");

  //  Queries
  console.log("\nAll Products:");
  console.log(await Product.find());

  console.log("\nFiltered by Category (Clothing):");
  console.log(await Product.find({ category: "Clothing" }));

  console.log("\nProject Variant Details (only name + variants):");
  console.log(await Product.find({}, { name: 1, variants: 1, _id: 0 }));

  mongoose.connection.close();
};

run();
