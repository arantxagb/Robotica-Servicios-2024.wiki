# Objective

For this project, we have an intelligent vacuum cleaner that is equipped with the ability to track its location at all times and has access to a complete map of the house. The goal is to develop a cleaning route for the vacuum cleaner using the Backtracking Search Algorithm (BSA). The objective is to ensure that the vacuum cleaner efficiently covers the entire house, minimizing redundant passes over the same areas as much as possible.

## Part One: Conversion

The first step we needed to take was to calculate the conversion between a point on the 2D map and its corresponding counterpart in Gazebo's 3D environment. The provided formula for this conversion was as follows:

![image](https://github.com/user-attachments/assets/694a00f1-ddbf-49c3-986c-abca9cf586d4)

We adapted this formula to our specific case and transformed it into the following:

![image](https://github.com/user-attachments/assets/f900c1da-11b7-4f0d-b349-45b421ab9779)

In this instance, the first function serves as the inverse of the second.

## Part Two: The Map

Next, we faced the more challenging aspect of the project: creating the map. To accomplish this, I divided the map into n cells using the following function:

![image](https://github.com/user-attachments/assets/5b4e9c0f-988f-4aed-a82b-a07574b3f16f)

This function traverses the map by rows and columns. To simplify access to each cell, I stored the coordinates of its top-left corner in an array:

![image](https://github.com/user-attachments/assets/edbd5d48-00bc-4ce6-b85e-0e6da577ba66)

This approach significantly simplifies the process of determining which cell contains each point on the map.

# Parte tres, BSA

El trabajo ahora era coger todas las celdillas y con BSA crear una ruta que no se repitiera innecesariamente. Para ello lo implementamos de la siguiente manera: 
