This is an excellent initiative. In Sri Lanka, cadastral (land boundary) data is often missing from public maps, so building a "layer" for your local council is the standard way to solve this.

Here is the breakdown of the process, the technical terms, and how to implement it.

1. The Technical Term
The industry term for what you are building is a GIS (Geographic Information System).

Specifically, the process of putting your land parcels on top of Google Maps is called Data Layering or creating a Vector Overlay.

Base Map: This is the standard Google Map (roads, satellite view).

Feature Layer (Your Data): This is the custom "transparent sheet" you put on top, containing your Landparcels (Polygons) and Taxable Units (Attributes).

2. The Important Distinction
You cannot add these details to the public Google Maps that everyone uses (like you would add a missing restaurant). Google does not accept private property boundaries from the public.

Instead, you must build a Custom Web Application (using the Google Maps API) that loads your private data on top of the Google Map. Only the people with access to your system (council staff) will see these details.

3. How to do it (The Process)
To show Landparcels and Taxable Units, you need three things: Geometry (the shape), Attributes (the data), and a Format (GeoJSON).

Step A: Define the Data Format (GeoJSON)
The standard standard for this is GeoJSON. It allows you to store the shape of the land and the data (tax details) in one text block.

Here is how you would structure one land parcel in your system:

```
{
  "type": "Feature",
  "geometry": {
    "type": "Polygon",
    "coordinates": [
      [
        [79.861243, 6.927079],  // Corner 1 (Longitude, Latitude)
        [79.861500, 6.927079],  // Corner 2
        [79.861500, 6.927300],  // Corner 3
        [79.861243, 6.927300],  // Corner 4
        [79.861243, 6.927079]   // Back to Corner 1 to close the shape
      ]
    ]
  },
  "properties": {
    "parcel_id": "GAM-001-A",
    "owner_name": "K. Perera",
    "address": "12 Temple Road, Gampaha",
    "taxable_units": [
      { "unit_id": "U1", "type": "House", "annual_tax": 5000 },
      { "unit_id": "U2", "type": "Shop Annex", "annual_tax": 12000 }
    ],
    "total_tax_due": 17000
  }
}
```

Step B: Implementation (The Code Logic)
You will need a web developer to use the Google Maps JavaScript API.

Initialize the Map: Load a standard Google Map centered on your council area.

Load the Data Layer: Use the command map.data.loadGeoJson('your_data_file.json').

Style the Layer: Tell the map to color the polygons (e.g., Red for unpaid tax, Green for paid).

Add Interactivity: Add a "click listener". When a council officer clicks a parcel, a pop-up (Info Window) appears showing the properties (Owner name, Taxable units list) defined above.


