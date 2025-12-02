# Algorithms Project — NYC Taxi Data Processing

This project analyzes a real NYC taxi dataset using custom Python functions and classic algorithms.
It includes data parsing, statistics, feature engineering, sorting performance, and building a mobility graph.

## Project Structure

### 1. read_file.py

Reads the raw nyc_dataset_small.txt file and converts it into a structured list of dictionaries.
Automatically converts numeric fields to floats and pickup/dropoff times to datetime objects.
This file is the base parser used for other tasks.

### 2. calculate_stats.py

Computes minimum, maximum, and average values for key columns:

- passenger_count
- fare_amount
- total_amount
- tip_amount

Runs a full scan of the dataset and returns clean summary statistics.

### 3. count_trips.py

Counts how many trips were made from each zone.
Uses two helpers:

- zone_idss() to extract zone IDs from the dataset
- zone_names() to load the taxi zone lookup CSV

Returns a dictionary {zone_name: number_of_trips}.

### 4. calculate_speed.py

Calculates minimum, average, and maximum speed (km/h) for selected zones.
Handles messy time formats, midnight crossings, and converts durations into seconds.
Speeds are computed as:
distance_km / (duration_seconds / 3600).

### 5. quicksort.py

Implements quicksort from scratch and applies it to real numeric fields:

- passenger count
- fare amount
- total amount
- tip amount

Also measures total execution time on each dataset.

### 6. heapsort.py

Implements heapsort (max-heap) and applies it to the same numeric fields as quicksort.
Times the execution and allows comparison between both sorting algorithms.

### 7. build_graph.py

Builds a NetworkX graph where:

- nodes = pickup and dropoff locations

- edge thickness = number of trips between two locations

Visualizes the mobility network with matplotlib using weighted edges.

## Summary

This project demonstrates:

- Data parsing & cleaning

- Feature engineering

- Summary statistics

- Sorting algorithm implementation

- Graph construction & visualization

All files work together to analyze real taxi trip behavior using algorithmic techniques.