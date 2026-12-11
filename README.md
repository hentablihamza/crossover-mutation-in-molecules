# Crossover and mutation in molecular generation

A genetic algorithm (GA) for molecules keeps a population of candidate structures, scores them, and reproduces the better ones. Two operators do the generating. **Crossover** builds a child from pieces of two parents, mixing substructures found separately. **Mutation** makes one small change to a single molecule, bringing in variation that recombination cannot reach. Selection then decides which molecules become the next generation's parents.

What separates one method from another is the representation the operators edit. The same two ideas look different on a molecular graph, a SMILES string, a SELFIES string, a set of fragments, or a synthesis route, and each choice sets how often a child is even a valid molecule. This repository works through each family with short, commented RDKit code you can run, and draws the before/after molecules so every operator's effect is visible.

The companion repository [ga-molecular-generation](https://github.com/hentablihamza/ga-molecular-generation) puts the graph operators here inside a full GA that rediscovers a target molecule. Read this one for the operators; read that one for the operators at work.

## What is inside

Two notebooks, both executed so you can read the results before running anything.

### [`crossover_and_mutation.ipynb`](crossover_and_mutation.ipynb)

| Section | Operator family |
|---|---|
| 1 | The big picture: crossover vs mutation, and a table of representations |
| 2 | Graph crossover, non-ring cut and recombine (GB-GA, GuacaMol Graph GA) |
| 3 | Graph crossover, ring recombine from two ring-bond cuts |
| 4 | The graph mutation menu: append, insert, change atom, change bond order, add ring |
| 5 | SMILES string operators and the validity problem (ChemGE, DeepSMILES) |
| 6 | Fragment operators: BRICS decompose and build, RECAP decompose |
| 7 | Validity, canonical de-duplication, and a novelty check |
| 8 | Exploration vs exploitation, measured as parent-to-child similarity |
| 9 | Where these appear in real tools, and GA vs learned generators |

### [`selfies_operators.ipynb`](selfies_operators.ipynb)

| Section | Topic |
|---|---|
| 1 | Encode and decode, and a check that every mutant is valid |
| 2 | Point mutation over several reordered representations (STONED) |
| 3 | Mutation position as the exploration/exploitation knob |
| 4 | Interpolation between two molecules used as a crossover (STONED, JANUS) |

## How these show up in real tools

GB-GA and the GuacaMol Graph GA use the graph operators from sections 2 to 4. GuacaMol's SMILES GA and ChemGE use the string mutation of section 5. STONED and JANUS use the SELFIES operators of the second notebook. MOSES ships a BRICS combinatorial baseline like section 6. REINVENT is a learned generator rather than a GA, and sits in the contrast at the end of section 9.

One detail worth flagging, because it bites people who read only the paper: the GuacaMol paper describes the Graph GA with a mutation probability of **0.5**, while the GuacaMol baselines code defaults to `mutation_rate = 0.01`. Both numbers are in use. When you reproduce a result, check the code.

## Running the notebooks

### Locally (conda)

```bash
conda create -n py38 python=3.8
conda activate py38
pip install -r requirements.txt
jupyter notebook   # or open the .ipynb files in Spyder / VS Code
```

RDKit installs from pip on recent versions; on older setups use `conda install -c conda-forge rdkit` instead. The SELFIES notebook needs the `selfies` package, which is in `requirements.txt` and also has a commented install cell at the top for Colab.

### In Colab

- Main notebook: [open in Colab](https://colab.research.google.com/github/hentablihamza/crossover-mutation-in-molecules/blob/main/crossover_and_mutation.ipynb)
- SELFIES notebook: [open in Colab](https://colab.research.google.com/github/hentablihamza/crossover-mutation-in-molecules/blob/main/selfies_operators.ipynb)

Uncomment the first install cell in each notebook when running on Colab.

## Notes on the code

The operators are written to be read, not to be fast or exhaustive. A few cells use deliberately simple versions and say so: the SMILES validity check uses a toy single-character editor, and the ring crossover cuts two random ring bonds rather than the exact adjacency patterns in the GB-GA source. Similarity figures use Morgan/ECFP4 fingerprints (radius 2, 2048 bits). Random seeds are fixed so the figures reproduce. Any number labelled illustrative is from a small in-notebook experiment, not a literature value; literature numbers are cited where they appear.

## References

1. Jensen J.H. *A graph-based genetic algorithm and generative model/Monte Carlo tree search for the exploration of chemical space.* Chemical Science 2019, 10(12), 3567–3572. https://doi.org/10.1039/c8sc05372c
2. Brown N., Fiscato M., Segler M.H.S., Vaucher A.C. *GuacaMol: Benchmarking Models for de Novo Molecular Design.* J. Chem. Inf. Model. 2019, 59(3), 1096–1108. https://doi.org/10.1021/acs.jcim.8b00839
3. Brown N., McKay B., Gilardoni F., Gasteiger J. *A Graph-Based Genetic Algorithm and Its Application to the Multiobjective Evolution of Median Molecules.* J. Chem. Inf. Comput. Sci. 2004, 44(3), 1079–1087. https://doi.org/10.1021/ci034290p
4. Virshup A.M., Contreras-García J., Wipf P., Yang W., Beratan D.N. *Stochastic Voyages into Uncharted Chemical Space Produce a Representative Library of All Possible Drug-Like Compounds* (ACSESS). J. Am. Chem. Soc. 2013, 135(19), 7296–7303. https://doi.org/10.1021/ja401184g
5. Yoshikawa N., Terayama K., Sumita M., Homma T., Oono K., Tsuda K. *Population-based De Novo Molecule Generation, Using Grammatical Evolution* (ChemGE). Chemistry Letters 2018, 47(11), 1431–1434. https://doi.org/10.1246/cl.180665
6. O'Boyle N.M., Dalke A. *DeepSMILES: An Adaptation of SMILES for Use in Machine-Learning of Chemical Structures.* ChemRxiv 2018 (preprint). https://doi.org/10.26434/chemrxiv.7097960
7. Krenn M., Häse F., Nigam A., Friederich P., Aspuru-Guzik A. *Self-referencing embedded strings (SELFIES): A 100% robust molecular string representation.* Machine Learning: Science and Technology 2020, 1, 045024. https://doi.org/10.1088/2632-2153/aba947
8. Krenn M. et al. *SELFIES and the future of molecular string representations.* Patterns 2022, 3(10), 100588. https://doi.org/10.1016/j.patter.2022.100588
9. Nigam A., Pollice R., Krenn M., Gomes G.d.P., Aspuru-Guzik A. *Beyond generative models: superfast traversal, optimization, novelty, exploration and discovery (STONED) algorithm for molecules using SELFIES.* Chemical Science 2021, 12(20), 7079–7090. https://doi.org/10.1039/d1sc00231g
10. Nigam A., Pollice R., Aspuru-Guzik A. *Parallel tempered genetic algorithm guided by deep neural networks for inverse molecular design* (JANUS). Digital Discovery 2022, 1(4), 390–404. https://doi.org/10.1039/D2DD00003B
11. Lewell X.Q., Judd D.B., Watson S.P., Hann M.M. *RECAP – Retrosynthetic Combinatorial Analysis Procedure.* J. Chem. Inf. Comput. Sci. 1998, 38(3), 511–522. https://doi.org/10.1021/ci970429i
12. Degen J., Wegscheid-Gerlach C., Zaliani A., Rarey M. *On the Art of Compiling and Using 'Drug-Like' Chemical Fragment Spaces* (BRICS). ChemMedChem 2008, 3(10), 1503–1507. https://doi.org/10.1002/cmdc.200800178
13. Polishchuk P. *CReM: chemically reasonable mutations framework for structure generation.* J. Cheminform. 2020, 12, 28. https://doi.org/10.1186/s13321-020-00431-w
14. Leguy J., Cauchy T., Glavatskikh M., Duval B., Da Mota B. *EvoMol: a flexible and interpretable evolutionary algorithm for unbiased de novo molecular generation.* J. Cheminform. 2020, 12, 55. https://doi.org/10.1186/s13321-020-00458-z
15. Hoksza D., Škoda P., Voršilák M., Svozil D. *Molpher: a software framework for systematic chemical space exploration.* J. Cheminform. 2014, 6, 7. https://doi.org/10.1186/1758-2946-6-7
16. Polykovskiy D. et al. *Molecular Sets (MOSES): A Benchmarking Platform for Molecular Generation Models.* Front. Pharmacol. 2020, 11, 565644. https://doi.org/10.3389/fphar.2020.565644
17. Blaschke T. et al. *REINVENT 2.0: An AI Tool for De Novo Drug Design.* J. Chem. Inf. Model. 2020, 60(12), 5918–5922. https://doi.org/10.1021/acs.jcim.0c00915
18. Loeffler H.H. et al. *Reinvent 4: Modern AI-driven generative molecule design.* J. Cheminform. 2024, 16, 20. https://doi.org/10.1186/s13321-024-00812-5
19. Fialková V. et al. *LibINVENT: Reaction-based Generative Scaffold Decoration for in Silico Library Design.* J. Chem. Inf. Model. 2022, 62(9), 2046–2063. https://doi.org/10.1021/acs.jcim.1c00469
20. Gao W., Mercado R., Coley C.W. *Amortized Tree Generation for Bottom-up Synthesis Planning and Synthesizable Molecular Design* (SynNet). ICLR 2022. https://arxiv.org/abs/2110.06389
21. Lo A., Coley C.W., Matusik W. *A Genetic Algorithm for Navigating Synthesizable Molecular Spaces* (SynGA). arXiv:2509.20719, 2025 (preprint). https://arxiv.org/abs/2509.20719
22. Tripp A., Hernández-Lobato J.M. *Genetic algorithms are strong baselines for molecule generation.* arXiv:2310.09267, 2023. https://arxiv.org/abs/2310.09267
23. RDKit blog, *A BRICS tutorial*, 2025. https://greglandrum.github.io/rdkit-blog/posts/2025-08-15-BRICS-tutorial.html

## License

Released under the MIT License. See [LICENSE](LICENSE).
