# End-to-End-Book-Recommender-System

## Workflow

- config.yaml
- entity
- config/configuration.py
- components
- pipeline
- main.py
- app.py


# How to run?
### STEPS:

Clone the repository

```bash
https://github.com/entbappy/End-to-End-Book-Recommender-System.git
```

### STEP 01- Create a virtual environment

```bash
python -m venv venv
```

```bash
venv\Scripts\activate  # On Windows
```

### STEP 02- install the requirements
```bash
pip install -r requirements.txt
```

### STEP 03- Run the training pipeline
```bash
python main.py
```

### STEP 04- Run the Streamlit app
```bash
streamlit run app.py
