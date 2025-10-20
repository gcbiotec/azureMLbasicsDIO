# azureMLbasicsDIO

Is there a relationship between humidity and temperature? What about between humidity and apparent temperature? Can you predict the apparent temperature given the humidity?

The dataset can be found here: https://www.kaggle.com/datasets/budincsevity/szeged-weather
-----

**Unlocking Logistic Regression in Azure ML: A Dual Approach with Automated ML and Designer**

As machine learning continues to transform industries, Azure Machine Learning provides powerful tools for developing and deploying robust models. This article explores how to implement logistic regression models using two distinct, yet equally effective, approaches within Azure ML: Automated ML and the visual Designer. We'll walk through the process, highlighting the strengths of each method.

**Understanding Logistic Regression**

Logistic regression is a fundamental classification algorithm used to predict the probability of a binary outcome (e.g., yes/no, true/false) based on one or more independent variables. While its name includes "regression," it's primarily a classification technique, making it ideal for scenarios like predicting customer churn, disease presence, or, in our case, potentially classifying weather patterns or other categorical outcomes.

**1. Automated ML: Efficiency and Speed**

Automated Machine Learning (AutoML) in Azure ML streamlines the model development process by automating the iterative and time-consuming tasks of algorithm selection, hyperparameter tuning, and model validation. This approach is particularly beneficial for data scientists, analysts, and developers who want to build high-quality ML models with efficiency and productivity, even without extensive programming knowledge.

**The Automated ML Process:**

  * **Resource Setup:** Begin by creating a resource group and an Azure ML instance. Ensure public network access is enabled and launch the ML Studio.
  * **Data Ingestion:** In the 'notebooks' section of the studio, upload your dataset (e.g., a `.csv` file). These files are stored in the workspace file share and are accessible across the workspace.
  * **Compute Instance:** Connect to an Azure Machine Learning compute resource to run notebooks and scripts. For testing, a basic configuration like `Standard_DS11_v2` (2 cores, 14GB RAM, 28GB storage) is often sufficient.
  * **Dataset Creation:** Create a new dataset from your uploaded file. Remember to select 'Tabular' as the type and choose 'From Local Files' as the source. Verify that the content is correctly identified in the preview.
  * **Schema Selection:** In the 'Schema' tab, select the columns relevant for your model.
  * **Automated ML Run:**
      * Navigate to the 'Automated ML' section in Azure ML Studio and create a new automated ML run.
      * Select your dataset and choose 'Regression' as the task type. Although logistic regression is a classification task, AutoML can handle various problem types including classification, regression, and forecasting.
      * Configure the target column – the values you want to predict.
      * For testing purposes, you can limit the models used (e.g., to `XGBoostRegressor`).
      * Automated ML will then create multiple pipelines in parallel, trying different algorithms and parameters to find the best model based on your specified metric.
  * **Evaluation:** Automated ML generates evaluation metrics and charts for each model, helping you measure performance. You can also generate a responsible AI dashboard for a holistic assessment. For logistic regression, metrics like `log_loss` are crucial, aiming for values closer to 0.

**2. Designer: Visual Workflow and Control**

The Azure Machine Learning Designer offers a visual, drag-and-drop interface for building, training, and deploying machine learning models without writing code. This approach provides greater control over each step of the pipeline, making it ideal for those who prefer a graphical workflow or need to implement specific custom logic.

**The Designer Process:**

  * **Workspace Setup:** Ensure you have an Azure Machine Learning workspace. If your workspace uses a virtual network, additional configuration steps might be needed.
  * **Pipeline Creation:** Sign in to Azure ML Studio, select 'Designer' from the sidebar, and choose to create a new pipeline using classic prebuilt components.
  * **Data Selection:** Drag your dataset onto the canvas. The Designer includes sample datasets, but you'll use your own prepared data.
  * **Data Preparation:**
      * Add a 'Select Columns in Dataset' component to choose the features for your model. Connect your dataset to this component.
      * Add a 'Split Data' component to divide your data into training and testing sets (e.g., 80% for training, 20% for testing). Ensure the correct output is connected to the next step.
  * **Model Training (Logistic Regression):**
      * For logistic regression, you would typically use either the 'Two-Class Logistic Regression' or 'Multiclass Logistic Regression' component, depending on your target variable.
      * Connect the training data output from the 'Split Data' component to the input of your chosen logistic regression component.
      * Connect the logistic regression component to a 'Train Model' component.
      * Configure the 'Train Model' component by specifying the label column (your target variable).
      * You can also configure parameters like 'Optimization tolerance', 'L1 regularization weight', and 'L2 regularization weight' to prevent overfitting.
  * **Evaluation:** After training, you can use an 'Evaluate Model' component to assess the model's performance on the test data.
  * **Deployment (Optional):** Once satisfied with the model's performance, you can deploy it as a web service.

**Key Differences and When to Use Each**

| Feature           | Automated ML                                          | Designer                                                       |
| :---------------- | :---------------------------------------------------- | :------------------------------------------------------------- |
| **Ease of Use**   | High – automates most steps                           | Moderate – visual, but requires understanding components       |
| **Control**       | Less – relies on automated algorithm selection        | High – explicit control over each pipeline step                |
| **Speed**         | Faster for quick model development and iteration      | Can be slower for initial setup, but precise                   |
| **Customization** | Limited, primarily through configuration settings     | Extensive, allows for custom logic and components              |
| **Best For**      | Rapid prototyping, baseline models, less ML expertise | Complex workflows, specific algorithm choices, visual learners |

**Conclusion**

Azure ML empowers users with flexible options for building machine learning models. Whether you prioritize speed and automation with Automated ML or demand granular control and visual clarity with the Designer, both approaches offer robust capabilities for implementing logistic regression. By understanding the strengths of each, you can choose the method that best fits your project requirements and expertise, ultimately accelerating your journey from data to deployed models.

-----
