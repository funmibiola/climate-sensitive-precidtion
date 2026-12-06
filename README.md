{
 "cells": [
  {
   "cell_type": "markdown",
   "id": "316def46-a22c-4a27-bb7d-31659c3531d0",
   "metadata": {},
   "source": [
    "A machine learning classification project that predict whether recorded mortality cases are climate-sensitive based on demographic,geographic and weather features."
   ]
  },
  {
   "cell_type": "markdown",
   "id": "c33e3c8b-673e-41a5-8c06-7e0ed827ff05",
   "metadata": {},
   "source": [
    "The dataset include demographic details,location coordinates, and local weather measurement:\n",
    "Target Variable : is _ climate_ sensitive (Binary classfication)\n",
    "\n",
    "Features Used : zone ,gender,age,avg_temperature,max_ temperature,min_temperature,precipitation, latitude,longitude, and location\n",
    "\n",
    "Dropped Colums : ID  and deathdate\n"
   ]
  },
  {
   "cell_type": "markdown",
   "id": "a9d4788d-2cae-4e85-af4f-5d9e04dc0f57",
   "metadata": {},
   "source": [
    "Data Preprocessing: Removed non _predictive colums(ID,Daathdate) and applied one-hot encoding(pd.get_dummies)to convert categorical columns(zone ,gender,location) into numerical values.\n",
    "\n",
    "Train-Test Split: Split the dataset into 80% training and 20% testing sets using stratified sampling(Stratify=y) to preserve class balance.\n",
    "\n",
    "Model Training & Evaluation: Trained a RandomForestClassifier on the training set and evaluted performance on unseen test data using accurancy and a classification report."
   ]
  },
  {
   "cell_type": "markdown",
   "id": "dc67da56-f490-41c4-9a4f-620f05a2fb8b",
   "metadata": {},
   "source": [
    "##Result\n",
    "\n",
    "TEST Accuracy : 0.69 (69%)"
   ]
  },
  {
   "cell_type": "markdown",
   "id": "1a30eae1-8098-40c4-8ebe-1623ab244bb1",
   "metadata": {},
   "source": [
    "Future Improvements\n",
    "\n",
    "Extract seasonal and monthly features from 'deathdate'.\n",
    "\n",
    "Engineer temperature range features(max_temperture, min_temperture).\n",
    "\n",
    "Compare additional algorithms (such as Gradient Boosting or Logistic Regression) and tune  hyperparameters"
   ]
  },
  {
   "cell_type": "code",
   "execution_count": null,
   "id": "d5bd69e2-4e59-46c7-8117-bdb6a3d1528d",
   "metadata": {},
   "outputs": [],
   "source": []
  }
 ],
 "metadata": {
  "kernelspec": {
   "display_name": "Python 3 (ipykernel)",
   "language": "python",
   "name": "python3"
  },
  "language_info": {
   "codemirror_mode": {
    "name": "ipython",
    "version": 3
   },
   "file_extension": ".py",
   "mimetype": "text/x-python",
   "name": "python",
   "nbconvert_exporter": "python",
   "pygments_lexer": "ipython3",
   "version": "3.14.6"
  }
 },
 "nbformat": 4,
 "nbformat_minor": 5
}
