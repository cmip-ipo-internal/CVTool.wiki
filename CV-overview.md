
# CMIP Controlled Vocabulary 

## Conventions

- Description: CV file format identifier
- Schema: String regex, e.g. `"^CF-1.7 CMIP-6.[0-3]\\( UGRID-1.0\\)\\{0,\\}$"`
- Location: Top level

## activity_id

- Description: Modeling activity like CMIP, ScenarioMIP, etc
- Schema: Enumerated list of activity names
- Location: `activity_id` object
- Example:

```json
"activity_id": {
  "CMIP": "CMIP DECK experiments",
  "ScenarioMIP": "Scenario simulations" 
}
```

## institution_id

- Description: Institutions running the model
- Schema: Enumerated list of institution names 
- Location: `institution_id` object
- Example: 

```json
"institution_id": {
  "MOHC": "Met Office Hadley Centre, UK",
  "NCAR": "National Center for Atmospheric Research, US"
}
```

## source_id 

- Description: Specific model identifier
- Schema: Enumerated list of model names
- Location: `source_id` object 
- Example:

```json
"source_id": {
  "HadCM3": "Met Office HadCM3 model",
  "CESM2": "NCAR CESM2 model"
}
```

## experiment_id

- Description: CMIP experiments like historical, amip, abrupt-4xCO2
- Schema:
  - `experiment`: Description text 
  - `activity_id`: Valid activity_ids
  - `required_model_components`: Required model configurations
- Location: `experiment_id` object
- Example:

```json
"experiment_id": {
  "historical": {
    "activity_id": ["CMIP"], 
    "required_model_components": ["AOGCM"]
  }
}
```

## frequency

- Description: Time frequency labels like day, month, year
- Schema: Enumerated list of frequency names
- Location: `frequency` object

## realm

- Description: Modeling realm names like atmos, ocean, land
- Schema: Enumerated list of realm names
- Location: `realm` object




## Top-Level Fields

- `Conventions` - Specifies the format of the CV file, e.g. `"Conventions": ["^CF-1.7 CMIP-6.[0-3]\\( UGRID-1.0\\)\\{0,\\}$"]`

- `required_global_attributes` - Lists global attributes that must be present in CMIP datasets, e.g. `"source_id"`, `"experiment_id"` 

- `version_metadata` - Provides version info for the CV itself, e.g. `"CV_collection_version": "0.0.1"`

## Controlled Vocabularies 

The CV defines controlled vocabularies for terms used in CMIP directory paths and filenames (the DRS) and dataset attributes.

- `activity_id` - Modeling activities like `"CMIP"`, `"ScenarioMIP"`

- `institution_id` - Institutions running the models, e.g. `"MOHC"`, `"NCAR"`

- `source_id` - Specific model names, e.g. `"HadCM3"`, `"CESM2"`

- `experiment_id` - Experiments like `"historical"`, `"abrupt-4xCO2"`

- `frequency` - Time frequencies like `"day"`, `"month"` 

- `modeling_realm` - Modeling domains like `"atmos"`, `"ocean"`

- `table_id` - CMOR output variable tables like `"Amon"`, `"LImon"`

Each vocabulary has a schema defining the allowed values, usually as an enumerated list.

## Experiment Metadata 

The `experiment_id` definitions provide important metadata:

- `activity_id` - Activities the experiment can be part of

- `parent_experiment_id` - Precursor experiments required

- `required_model_components` - Required model configurations

- `sub_experiment_id` - For experiments with multiple variants

## DRS Templates

The `DRS` section provides filename and directory path templates that construct CMIP DRS compliant paths and filenames using the controlled vocabularies.

## Additional Fields

There are additional fields for model configurations (`source_type`), licensing, grid formats, and more.
