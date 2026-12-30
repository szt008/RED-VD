# RED-VD

**Residual-Enhanced Differentiable Vehicle Dynamics Modeling for Autonomous Racing**

Zitong Shan<sup>1</sup>, Bolin Zhao<sup>1</sup>, Sheng Zhao<sup>1</sup>, Xianqi He<sup>1</sup>, Shuge Wu<sup>1</sup>, Yang Zhao<sup>2</sup>, Chen Lv<sup>1,\*</sup>

<sup>1</sup> School of Mechanical and Aerospace Engineering, Nanyang Technological University, Singapore<br>
<sup>2</sup> National Key Laboratory of Automotive Chassis Integration and Bionics, Jilin University, Changchun, China<br>
<sup>\*</sup> Corresponding author

*Manuscript under review.*

## Architecture

![Overall architecture of RED-VD](assets/architecture.png)

## Planned repository layout

```text
RED-VD/
├── src/
│   ├── differentiable_dynamics/   vehicle dynamics backbone and actuator model
│   └── dynamics_residual/         Transformer residual model
├── eval/
│   ├── open_loop/                 prediction error over the horizon
│   ├── closed_loop/               full laps with the motion controller
│   └── counterfactual/            tests beyond the handling limit
├── tools/                         dataset conversion and preprocessing
└── datasets/                      place for downloaded data
```

## Public dataset

The public-dataset experiment uses the AV-21 race car logs from Putnam Park, released with DeepDynamics: [linklab-uva/deep-dynamics](https://github.com/linklab-uva/deep-dynamics).

## License

The code will be released under the [GNU General Public License v3.0](LICENSE). The license does not cover the text and figures of the paper, including `assets/architecture.png`.

## Coming soon

The directories are placeholders for now. The code will be released in this repository after publication.
