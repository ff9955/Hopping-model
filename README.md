Python module and notebook for calculating time-dependent electronic populations of local exciton/charge-transfer states in 
model organic solar cell system.

Start off with electronic Hamiltonian based on lattice model of donor-acceptor interface. Assign site energies and electronic 
coupling, and use this to map to a rate constant matrix (K) where the site energies and couplings determine transfer rates based 
on semiclassical Marcus theory.

Obtain time-dependent populations through the relationship P(t) = exp(Kt)*P(t=0) where P is a vector of electronic state populations.

Compare output to non-adiabatic dynamics simulation with same electronic state space to check impact of charge/exciton 
delocalisation on the population dynamics.
