# SoulSync-final
python classify_with_xgboost.py --images yoga_poses\test --model pose_cls_xgboost.joblib --out final_xgboost_predictions.csv      
python train_xgboost.py --train_csv train_data_new.csv --test_csv test_data_new.csv --out_model pose_cls_xgboost.joblib --use_scores
python .\live_coach_xgboost.py --model .\pose_cls_xgboost.joblib --engine tflite --tflite .\movenet_thunder.tflite --mirror
