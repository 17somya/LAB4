# Android Project 4 - Campground Explorer App

Submitted by: **Somya Thakkar**

**Campground Explorer App** is an Android app that connects to the **National Park Service Campgrounds API** and displays a list of campgrounds.  
Each campground shows its **name, description, location (lat/long), and image**.  
Tapping on a campground navigates to a **Detail screen** where more information is displayed.  

Time spent: **2** hours spent in total

---

## Required Features

The following **required** functionality is completed:

* [x] User can see a scrollable list of campgrounds displayed using RecyclerView  
* [x] Each campground item displays **name, description, and image**  
* [x] Campgrounds data is loaded from the **NPS Campgrounds API**  
* [x] Images are loaded and displayed from URLs using **Glide**  
* [x] Tapping on a campground navigates to a **Detail screen**  
* [x] Detail screen shows **campground name, description, latitude/longitude, and image**  
* [x] Data is passed between activities using **Intents** and `Serializable`  

The following **optional** features are implemented:

* [ ] Improved layout styling with ConstraintLayout and custom fonts  
* [ ] Added convenience property to fetch the first valid campground image  
* [ ] Divider lines between RecyclerView rows for readability  
* [ ] Used `apikey.properties` to securely store API keys instead of hardcoding  

---

## Video Walkthrough

Here's a walkthrough of implemented features:

![LAB-4](https://github.com/user-attachments/assets/f1943625-e7a2-4d8b-84cd-ef37369f4858)

https://imgur.com/gallery/lab-4-abYqIf5#lqNUXzp

---

## Notes

Challenges encountered while building the app:

* **API Key Setup**  
  - Gradle initially failed due to missing `apikey.properties`.  
  - Fixed by creating `apikey.properties` with the `API_KEY` and syncing Gradle.  
  - This approach is more secure than hardcoding keys in Kotlin files.  

* **Nested JSON Parsing**  
  - The `images` field returned a **list of objects**, not a single string.  
  - Created a `CampgroundImage` data class and added a convenience property `imageUrl` in the `Campground` class.  

* **RecyclerView Adapter**  
  - Initially, nothing displayed because `getItemCount()` returned 0.  
  - Fixed by returning `campgrounds.size` and calling `notifyDataSetChanged()` after data load.  

* **Passing Data with Intents**  
  - Had to make `Campground` implement `Serializable` so it could be passed between activities.  
  - Used `putExtra()` in the adapter and `getSerializableExtra()` in `DetailActivity`.  

* **UI Issues**  
  - Fixed image stretching with Glide `.centerCrop()` and added padding to improve readability.  
  - Used ConstraintLayout to properly align name, description, and image in each row.  

---

## License

    Copyright 2025 Somya Thakkar

