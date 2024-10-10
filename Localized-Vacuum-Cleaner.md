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

This approach significantly simplifies the process of determining which cell contains each point on the map. With this, I can calculate the middle of each cell to create the path and I can know at every moment in which cell is my robot. I also simplified this with this two functions:

![image](https://github.com/user-attachments/assets/23a84bfb-8857-4abb-a5c8-3e3dc8bf8fae)

## Part Three: BSA

In this stage, the goal was to use BSA to create a route through all the cells, avoiding unnecessary repetitions. I used a version in which you follow the directions depending on the priority. I implemented this priority:

![image](https://github.com/user-attachments/assets/d9451d54-07d2-4f40-9da4-7add4fb5d88a)

Which means following this:
- If the north is free, the robot will move there.
- If not, it will check the west, and so on.

In this video, you can see how the route is being formed (this is one of the attempts, this video ins´t the final route, which is at the end of the blog)

[video_1.webm](https://github.com/user-attachments/assets/23b119fa-f3e9-4bac-9a0c-2de9d159412a)

In orange, we can see the return points being stored, in green the path taken by the robot, and in blue are the critical points.

## Part Four: The Path

At this point, we had a path filled with points, but we didn't want to keep all of them, as it was unnecessary for the robot to stop constantly. Therefore, we processed the path and transformed it into a new one that only includes the first and last point of each direction. We do not need the intermediate points since the movement is in a straight line. In the videos you will se that the robot moves faster as the next point is further.

## Part Five: The Movement

With the path and the map ready, all that was left was to navigate. I decided to first make a turn and align myself with the desired direction, and then move in a straight line to the destination. It has a proportional controller so it goes slower when it's near the target. For cells that need to be revisited and are farther away, I used the bfs algorithm.

For the normal navigation I separated the w and v speed because when I tried to do it all together I ended up with a robot that moved like this:

![Screenshot from 2024-10-08 17-38-39](https://github.com/user-attachments/assets/27755f9e-e031-4f0c-b9ab-c15b8498e976)

or like this:

![Screenshot from 2024-10-08 17-33-47](https://github.com/user-attachments/assets/8800a4b6-6fce-471d-b691-c783667d0b4f)


# Photos

Here are some photos of how does the map ends and the process it follows:

![Screenshot from 2024-10-09 18-25-48](https://github.com/user-attachments/assets/b1e3aa57-ae55-4d01-b093-0c5ec28de866)
![Screenshot from 2024-10-09 18-36-54](https://github.com/user-attachments/assets/47141f9c-dea1-451c-b274-b42329ba84d7)
![Screenshot from 2024-10-09 18-57-16](https://github.com/user-attachments/assets/c4e97019-6881-44d1-83d6-ed55e24ae306)
![Screenshot from 2024-10-09 23-33-09](https://github.com/user-attachments/assets/58d9df99-e94b-40e4-8919-f7880c80a91b)
![Screenshot from 2024-10-10 17-31-21](https://github.com/user-attachments/assets/154dff12-2810-469a-b61d-3261059c4236)

# Videos

Here are some videos of how the route is created, how does the robot clean the room and how does it navigate through the house.

[Screencast from 10-10-2024 05:54:21 PM.webm](https://github.com/user-attachments/assets/f7066fc7-07c6-485d-bb60-71eef605e572)

In this video you can see the final route being created.

[output.webm](https://github.com/user-attachments/assets/e69f0377-2a1a-40c7-8108-a7a86e5e7ec9)

Here is a video of how did the robot move before we shortened the path. You can see that it stops every meter more or less.

[output.webm](https://github.com/user-attachments/assets/572bad74-03db-43a9-9bc8-4c3849808d04)

Here is another video from before we shortened the path. You can also see how it gets out a critical point.

[output4.webm](https://github.com/user-attachments/assets/b0d0f1d9-20b7-4a10-99ca-d7df8fafe3f7)

Here is a similar video than before in which you can now see a smooth movement (fast because the video it's accelerated) You can see that it doesn't bump into the walls.

[output5.webm](https://github.com/user-attachments/assets/e3b5e801-3196-4ca7-a619-c72ee7802910)

In this video I just wanted to show another critical point and how it can get under the table.

[output2.webm](https://github.com/user-attachments/assets/71148b07-c867-4abf-be9c-a50d837c2541)

Here its the video of my last cleaning attempt, the photo of the result was shown before on the photo section.

Warning: If you have any problems with videos not loading, please try refreshing the page. I had that problem a couple of times.

**Thank you all for reading till this point ")**
