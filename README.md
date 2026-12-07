## ML FLOW EXPERIMENTS

import dagshub
https://dagshub.com/MohammadMaaz6229/mlflowexperiments.mlflow
dagshub.init(repo_owner='MohammadMaaz6229', repo_name='mlflowexperiments', mlflow=True)

import mlflow
with mlflow.start_run():
  mlflow.log_param('parameter name', 'value')
  mlflow.log_metric('metric name', 1)