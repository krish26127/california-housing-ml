# California Housing Price Predictor

This project predicts California housing prices using machine learning. It uses a Random Forest regressor with a full preprocessing pipeline including:

- Handling missing values
- Scaling numeric features
- Encoding categorical features
- Adding custom attributes like rooms per household, bedrooms ratio, and people per household

The model is trained on the California Housing dataset and evaluated using RMSE with a 95% confidence interval.  

## Files

- `california_housing_model.pkl` – Trained model
- `datasets/housing/` – Dataset
- `housing_price_predictor.py` – Main Python script
- `images/end_to_end_project/` – Visualizations

## Usage

```bash
# Clone repository
git clone https://github.com/krish26127/california-housing-ml.git
cd california-housing-ml

# Install dependencies
pip install -r requirements.txt

# Run prediction script
python housing_price_predictor.py

Notes
Model is saved as a .pkl file
RMSE on test set: ~49,604
95% confidence interval for RMSE: [47,458, 52,015]