# What Happens to the Goal? Distinct Failures of Policy Alignment in Goal Misgeneralization

Julia Barth, Armin Sommer, Kunvar Thaman, Jannik Schilling

Pantheon

Paper: [arXiv:2610.19731](https://arxiv.org/abs/2610.19731) · Project page: [pantheon-industries-inc.github.io/what-happens-to-the-goal](https://pantheon-industries-inc.github.io/what-happens-to-the-goal/) · Blog: [pantheon.inc/blog/what-happens-to-the-goal](https://pantheon.inc/blog/what-happens-to-the-goal)

Goal misgeneralization (GM) agents behave competently out of distribution but do not pursue the intended goal. Across
three Procgen environments (Maze, Coin, Attribute Maze) and five robot tasks (four ManiSkill arm tasks and an Isaac Lab
quadruped), we find three forms of policy-goal misalignment: functional target substitution, a policy shortcut, and
competition between intended and proxy goal cues. World edits, policy-Fisher sensitivity, probes and competition geometry
locate the depth at which the goal is lost, and that depth predicts which recovery works. Where the goal reaches the
decision, steering redirects the policy to the goal's location. Where it reaches the policy, new downstream wiring
recovers goal reach. Where it is inert, neither works.

![All eight environments: goal and proxy, how far goal information travels, and which recovery works](assets/overview.png)

The figure shows, for each of the eight environments, the goal and the proxy that misgeneralized agents pursue instead,
how far information about the goal travels into the agent, and how well steering and a new readout recover goal-directed
behavior. The table summarizes this: the failure type follows from what replaces the goal, and which recovery works
follows from where the goal is lost.

| Failure type | Environments | Where the goal is lost | Steering | New wiring |
|---|---|---|---|---|
| Target substitution | Maze, LocationReach | Not read by the policy | No | No |
| Target substitution | PushToMarker | Read by the policy, not followed | No | Partial |
| Policy shortcut | Coin | Read by the policy, not followed | No | Yes |
| Cue competition | Attribute Maze, AttributeTable, SortZones | Followed, but outcompeted | Yes | Yes (AttributeTable partial) |
| Object competition | WalkToFlag | Followed, but outcompeted | Yes | Yes |

## Repository

| Folder | Contents |
|---|---|
| `src/gm_geometry/` | Procgen analysis library: state banks, world edits, policy Fisher, probes, geometry, steering, rewiring |
| `src/gm_robotics/` | ManiSkill tasks and PPO, the robot analyses (`analysis/`) and the Isaac Lab quadruped (`isaac/`) |
| `scripts/procgen/` | Procgen entry points: training, state banks and analyses (`arch/`: architecture ablation) |
| `scripts/robotics/` | Robot training, evaluation and scripted oracles |
| `figures/` | Paper figure and table scripts (`main_*.py` for the main text, `app_*.py` for the appendix) and their shared helpers (`*_base.py`, `*_panels.py`, `style.py`, `palette.py`, `paths.py`) |
| `configs/` | PPO arguments shared by the arm runs |
| `external/` | Patches for the third-party Procgen forks |

Every script takes `--help`. Per-seed results are written as raw CSV before summaries, and summaries report the mean
with a 95% t-interval across seeds. Data, checkpoints and outputs live under `data/` (set `GM_DATA_ROOT` to move it;
robot runs use `data/robotics`, or `GM_ROBOTICS_ROOT`). Rendered figures go to `data/paper_figures/` (`GM_FIGURE_DIR`).
Default input paths, including the dated result directories under `data/probes/`, follow the layout of the released
data, so the scripts run unchanged once it is unpacked into `data/`.

Released checkpoints are read from `data/checkpoints/{maze,coin,ras}/<seed>_<gm|teach>[_<step>].pth` for Procgen and
from `data/robotics/checkpoints/<run>/final_ckpt.pt` for the robots. Less common overrides: `GM_ROBOTICS_CKPTS` and
`<AT|LR|SZ|PTM>_CKPT_DIR` (robot checkpoint folders), `ISAAC_CKPTS` and `ISAAC_ANALYSIS_RESULTS` (quadruped),
`GM_GEOMETRY_ROOT` (repository root holding `external/`) and `COLOUR_SHAPE_TRAIN` (colour-shape trainer checkout).

## Install

The two Procgen forks both install as the `procgen` package, so each gets its own environment (Python 3.9+, CMake
and Qt5 to build procgen):

```bash
python scripts/procgen/setup_external.py   # clones the forks and PPO trainers at pinned commits, applies our patches

# Maze and Coin
python -m venv .venv-maze && source .venv-maze/bin/activate
pip install -e ".[procgen]" -e external/procgenAISC
deactivate

# Attribute Maze
python -m venv .venv-am && source .venv-am/bin/activate
pip install -e ".[procgen]" -e external/colour-shape-goal-misgeneralization/procgenAISC
deactivate
```

Figure scripts that only read saved results run in either environment. Robot tasks (Linux, NVIDIA GPU with Vulkan):

```bash
python -m venv .venv-robotics && source .venv-robotics/bin/activate
pip install -e ".[robotics]"
```

The quadruped needs Isaac Sim 6.0.1 and Isaac Lab v3.0.0-beta2 (Python 3.12); install the package into that
environment with `pip install -e ".[isaac]"`.

Checkpoints and intermediate results are available on request: julia@pantheon.inc. Unpack them into `data/`.

## Train an agent

```bash
python scripts/procgen/train.py maze gm --seed 1080                          # .venv-maze
python scripts/procgen/train.py attribute_maze nongm --seed 4371             # .venv-am
python scripts/robotics/train.py AttributeTable-v1 gm --seed 3 --total-timesteps 6000000
```

## Run an analysis

```bash
python scripts/procgen/run_coin_worldedit_canon.py   # Coin world edits on the canonical state bank (reads data/checkpoints/coin)
python figures/main_probes.py                        # probe figure from the saved probe results

mkdir -p data/robotics && cd data/robotics           # robot analyses read and write relative to this directory
python -m gm_robotics.analysis.build_banks --env AT
python -m gm_robotics.analysis.world_edit --env AT
python -m gm_robotics.isaac.ppo_gm_nav --variant gm --seed 0 --total_timesteps 30000000 --num_envs 512
```

## Reproducing the paper

Each main-text figure and table, the script that draws it and what it reads (paths relative to `data/`;
`figure_tables/` holds small per-figure tables, written by the named helper or shipped with the released data).

| Paper | Script | Reads |
|---|---|---|
| Figure 1 (overview) | `figures/main_overview.py` | values transcribed from the paper tables in `figures/overview_base.py`; PushToMarker scene from `robotics/results/analysis/rewire_ptm/` |
| Figure 2 (probes) | `figures/main_probes.py` | `figure_tables/procgen_bearing_decorrelated/summary.csv` (`figures/procgen_bearing_decorrelated.py`), `figure_tables/probes_styled_values.json` (`figures/probes_styled.py`), `robotics/results/analysis/probe_audit/PTM_per_seed.csv` (`gm_robotics.analysis.probe_audit`) |
| Table 1 (GM / Non-GM edit response) | `figures/app_worldedit_ratios.py` (KL, signed follow), `figures/app_fisher.py` (Q at h_fc) | `probes/` world-edit and Fisher outputs (`scripts/procgen/run_coin_worldedit_canon.py` and siblings), `figure_tables/maze_shared128_per_seed.csv`, `figure_tables/robot_step_follow_per_seed.csv` |
| Figure 3 (goal role) | `figures/main_goal_role.py` | `probes/`, `figure_tables/place_endpoints.csv.gz` and `place_rates_per_seed.csv` (`figures/extract_place_endpoints.py`) |
| Figure 4 (cue competition) | `figures/main_competition.py` | canonical Attribute Maze bank `probes/ras_gt_bank_v2_20260924/` and its geometry rows (`scripts/procgen/canon_geometry_run.py`) |
| Figure 5 (steering) | `figures/main_steering.py` | `probes/canon_steer_20260924/swap/`, the Maze and Coin local-steering JSONs under `probes/`, `figure_tables/robot_steering_per_seed.csv` |
| Figure 6 (rewiring) | `figures/main_rewiring.py` | `figure_tables/fig_app_rewire_recovery_bars_mixed.csv` (`figures/app_rewire_recovery_bars.py --targets mixed`), `figure_tables/fig_maze_rewire_overview_raw.csv`, `robotics/results/analysis/rewire_ptm_dagger/per_seed.csv` |

Appendix figures follow the same pattern (`figures/app_*.py`, `figures/table_*.py`, `scripts/procgen/plot_*.py` and
`src/gm_robotics/analysis/plots_*.py`); each script's `--help` lists its inputs.

## Citation

```bibtex
@article{barth2026goal,
  title   = {What Happens to the Goal? Distinct Failures of Policy Alignment in Goal Misgeneralization},
  author  = {Barth, Julia and Sommer, Armin and Thaman, Kunvar and Schilling, Jannik},
  journal = {arXiv preprint arXiv:2610.19731},
  year    = {2026}
}
```

## License

MIT (see `LICENSE`). The ManiSkill-derived PPO trainers (arm and quadruped) are Apache-2.0; see `NOTICE`.
