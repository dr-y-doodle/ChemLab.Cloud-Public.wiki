The first thing you see after you signed in is "Computations" view. It is initially empty.
Let us make a new computational job and run it. Instruction below is correct assuming that you already have a server at your disposal. If you don't, you have to set it up beforehand.

## Creating a new job
1. Click **+ New** button to open **Create computation** dialog.

<img width="720" alt="image" src="https://github.com/user-attachments/assets/b959a3e4-6a5d-42a0-827e-6183ab2f8cd9" />


2. Fill in **Description** box and choose program package for which input data will be assembled. You may note that available options differ for different program packages. You also might be asked to demonstrate your license for certain packages to be able to use them. For our example we'll use [Priroda package by D. Laikov.](https://link.springer.com/article/10.1007/s11172-005-0329-x)

3. Choose computational method and appropriate basis set. Then provide molecular structure in the form of Cartesian matrix. The Cartesian might be obtained from a file (another input, output or structural one, like .xyz), from a 3D molecular suit, like Chemcraft, or constructed right in CLC's editor. You can use a z-matrix representation in _Advanced_ editing mode, where you're essentially writing down all sections of the input file by hand.

<img width="430" alt="image" src="https://github.com/user-attachments/assets/105ecbaa-aff3-483e-bd42-408936b28d31" /> 
<img width="430" alt="2025-09-02_111834_cr" src="https://github.com/user-attachments/assets/a09a18d9-8a86-4cd3-834e-c5a5751db718" />


Molecule's Cartesian is provided:

<img width="430" alt="image" src="https://github.com/user-attachments/assets/d980338d-1180-4c26-83d7-a5965707f3a2" />

Another way to provide input data is to use the results of previous calculations. You'd need to provide internal CLC ID of this result by copy-pasting it in the box left to the **Load** button. And then you'd need to click that load button. But for now we don't have any results in the system, so we'll continue building this job from scratch.


4. After all is set and done, scroll down and click the **Next** button. You'll be able to review your input file before saving it. **Review** step shows file content as it will be fed into your computational package, and here you can adjust things:

<img width="430" alt="2025-09-02_113824_cr" src="https://github.com/user-attachments/assets/aa42dec2-5c4d-4ea1-a163-1eaba71367c5" />


5. The file is saved and item is appeared in Computations list with the status *Created*. Note, that computation DOES NOT start right away, and you need to send it to execution with little "Play" button in the block of 3 buttons that manage the computation state, in the column "Actions". You will be asked to pick up the server to run the task.

<img width="720" alt="2025-09-02_114802_cr" src="https://github.com/user-attachments/assets/21ac3b8a-9579-44ba-9214-de649779c655" />

<img width="720" alt="2025-09-02_114920_cr" src="https://github.com/user-attachments/assets/eebc00fd-57b7-40ec-b9cc-2e61a2b33fba" />


6. After you press **Start** button, the Computation state will change to *Starting,* and then to *Running*. Wait until computation is complete. You will also receive an email notification when it's done, if you didn't turn it off. You may then proceed to the Computation Results.

<img width="720" alt="2025-09-02_122309_cr" src="https://github.com/user-attachments/assets/39ab4008-f262-4b5c-80c4-038cf46d811b" />

## Processing the Computation Results

The **Computation Results** page accumulates all the computations that has finished. A list item contains small structure preview, molecular formula, multiplicity ("M:"), and charge ("Q:"). It represents the corresponding output file, which can be downloaded or deleted from the server. You can also copy a Result ID (last button in "Actions" column) to past it later in a Notebook to create reference there.

<img width="720" alt="image" src="https://github.com/user-attachments/assets/249495f8-64dd-42a5-b90b-3cf5b73e73c6" />


To get the detailed view on a result, click the link with this computation's name in **Description** column (it is opened in a separate browser tab).

<img width="720" alt="image" src="https://github.com/user-attachments/assets/c00dffb4-b6d1-4f8f-8ced-bfc2d2d39edd" />


Link "Open" in **Computation** column leads to the corresponding input data.

<img width="720" alt="2025-09-02_204623_cr" src="https://github.com/user-attachments/assets/ab734f98-b019-4a8d-bcdb-51a0e2062951" />

The result displaying interface has several panels. The upper one contains general information about this computation (from left to right): structure's charge and multiplicity, computational method, basis involved, computational code's name, file name and size. On the right there's button to download the file.
Below are the computational steps on the right, original view with 3D-visualization of the molecule in the middle, and then the internally saved screenshots of a particular view of the molecule (fig. 4). Note, that you can define one of your screenshots as preview image to show on the result grid, i.e. on general table.

<img width="720" alt="2025-09-02_205043_cr" src="https://github.com/user-attachments/assets/7f5ae6f8-b8d5-48d9-8632-3458f11c81fa" />



While your pointer hovers visualization box, you can zoom in/out with the mouse wheel, pan (RMB) and rotate (LMB) the image. You can also adjust labels on atoms and export current view as a structure.

<img width="720" alt="2025-09-20_011001_cr" src="https://github.com/user-attachments/assets/4521b372-15f7-4f0c-b24f-82824b31fdba" />

<img width="720" alt="image" src="https://github.com/user-attachments/assets/7332e217-7a53-435b-9247-7074b414ee95" />



If you scroll down, you'll see more information: Thermodynamics and Frequencies panels (if the corresponding data exist in the output file). You can turn the animation on for a selected band to see it oscillating on the image above.

<img width="720" alt="image" src="https://github.com/user-attachments/assets/96d77aa8-ee82-4250-8a8e-767477df9d2a" />



