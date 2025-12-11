```
import geopandas as gpd
import matplotlib.pyplot as plt
import pandas as pd

url = "https://naturalearth.s3.amazonaws.com/110m_cultural/ne_110m_admin_0_countries.zip"
world = gpd.read_file(url)

print(world.head())

countries = world[world["ADMIN"].isin(["China", "Japan", "South Korea","Vietnam","Thailand","Malaysia","Singapore","Indonesia","Philippines","Myanmar","Cambodia","Laos"])]

color_map = {
    "China": "red",
    "Japan": "blue",
    "South Korea": "green",
    "Vietnam": "yellow",
    "Thailand": "orange",
    "Malaysia": "purple",
    "Singapore": "brown",
    "Indonesia": "gray",
    "Philippines": "pink",
    "Myanmar": "black",
    "Cambodia": "cyan",
    "Laos": "magenta"
}

fig, ax = plt.subplots(figsize=(10, 8))
countries.plot(ax=ax, color=countries["ADMIN"].map(color_map), edgecolor="black")

for idx, row in countries.iterrows():
    ax.text(row["geometry"].centroid.x, row["geometry"].centroid.y, row["ADMIN"], fontsize=8)

ax.set_title("East Asian Countries", fontsize=14)
ax.set_axis_off()
plt.show()
```
![plot](countries_east_asian.png)
```
data = {
    "city": ["Beijing", "Tokyo", "Seoul"],
    "lat": [39.9042, 35.6762, 37.5665],
    "lon": [116.4074, 139.6503, 126.9780]
}

capitals = gpd.GeoDataFrame(
    data,
    geometry=gpd.points_from_xy(data["lon"], data["lat"]),
    crs="EPSG:4326"
)

ax = countries.plot(color="lightblue", edgecolor="black", figsize=(8,6))
capitals.plot(ax=ax, color="red", markersize=40)

for idx, row in capitals.iterrows():
    ax.text(row["lon"], row["lat"], row["city"], fontsize=10)

ax.set_title("East Asia with Capital Cities")
ax.set_axis_off()
plt.show()
```
![plot](countries_w_capitals.png)
