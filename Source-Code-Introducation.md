### Introduction to Source Code Version 2.0

The software is mainly made up of four components: Simulation, UI(User Interface), Visulization, DataTool

agent.py or agent_model_obst3.py 
This is the agent class which defines the model of pedestrians.  

obst.py 
This is the obstruction class whcih defines the model of walls, doors and exits.  

data_func.py
It is in charge of reading data from input files to initialize models for computation.  

draw_func.py

math_func.py


simulation.py
This is the simulation class.  The computation core is implemented by integrating individual models of agents, walls, doors and exits.   
