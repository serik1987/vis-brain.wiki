_Understanding this article requires initial Javascript skills. You can easily achieve them following [this tutorial](https://www.codecademy.com/learn/introduction-to-javascript)_

Every vis-brain model is defined as Javascript object. Parameters of the model are defined as properties of this object. For example, standard model of the LGN ON layer can be defined in the following way:

```
let lgn_on = {
    type: "layer",
    stimulus_acceptable: true,
    output: {
        resolution_x: 0.05,
        resolution_y: 0.05
    },
    mechanism: "abstract:glm.lgn",
    saturation: {
        type: "abstract_saturatopn",
        enabled: true,
        mechanism: "abstract_saturation:half_of_sigmoid",
        saturation_scale: 0.0
    },
    temporal_filter: {
        tau_center: 10,
        tau_surround: 20,
        tau_late: 64,
        K: 1,
        saturation: 100
    },
    spatial_filter: {
        sigma_center: 0.30,
        sigma_surround: 1.50,
        K: 1,
        E0: 0
    },
    L_spont: 10,
    rf_type: "on",
    latency: 20
};
```

You can see a model that contains a lot of properties. The properties can have:
* String values (e.g., `rf_type`, `type` etc.)
* Integer values
* Float values (`L_spont`, `latency` etc.)
* Boolean properties (`stimulus_acceptable`)
* Array properties
* Object properties (`output`, `saturation`, `temporal filter` etc.). Object properties can be used for defining the parent-child paradigm.

When assigning values to the model properties please, bear in mind that although Javascript allows to assign e.g., string values to the integer property, vis-brain expects that String property will have string value. If such expectation doesn't meet vis-brain fails.

Using Javascript you can realize the following operations on models.

Assign model parameters

`lgn_on.spatial_filter.sigma_center = 0.70;`

Define models

```
let lgn_on = {
...
}
```

Create models from the prototypes

`let lgn_off = Object.create(lgn_on)`

Assign set of model properties:

Method 1.

```
with (lgn_on.spatial_filter){
E0 = 10;
K = 0.5;
sigma_surround = 1.0;
}
```

Method 2.
```
Object.assign(lgn_on.spatial_filter, {
E0: 10,
K: 0.5,
sigma_surround: 1.0
});
```

The detailed parameter description is given in the on the last section.

[Previous](https://github.com/serik1987/vis-brain/wiki/Model-parameters-theory) [Content](https://github.com/serik1987/vis-brain/wiki/Setting-model-parameters) [Next](https://github.com/serik1987/vis-brain/wiki/Creating-custom-models-in-GUI)