The way Galaxy is currently setup is that each tool runs in its own conda environment,\
which is defined by _\<requirements\>_ in the .xml of each tool.\
\
For testing purposes it can be useful to create conda environments outside of Galaxy\
(assuming that conda has been installed):\
`conda create -n HVT python=3.7`\
`conda activate HVT`\
\t Work in the environment, install additional packages if required.\
`conda deactivate`\
\
where HV is the _name_(-n) of the new conda environment (in this case for data HarVesTing)\

\
List all available conda environments:\
`conda info -e`