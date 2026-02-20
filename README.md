# 📊 Machine Learning Model Evaluation Report

This repository contains the complete performance evaluation of different Machine Learning strategies across multiple datasets.

---

## 📌 Evaluation Categories

- Missing Value Handling
- Encoding Techniques
- Label Distribution Handling
- Classification Models
- Regression Models
- Feature Scaling Methods


---

## 📊 Complete Results (Interactive Spreadsheet)

For detailed numerical results across all categories, refer to the interactive Google Sheets document:

<p align="center">
  <a href="https://docs.google.com/spreadsheets/d/14TxPrEAlK0tVUISPH_6hw9soZMgb6FB_9sv2CrN5dU4/edit?usp=sharing" target="_blank">
    <b>📥 Open Full Evaluation Table</b>
  </a>
</p>




---



---

## 📋 Complete Results Table

<div style="overflow-x:auto;">

<table border="1" cellpadding="6" cellspacing="0">
<thead>
<tr>
<th>Category</th>
<th>Dataset</th>
<th>Strategy</th>
<th>Result</th>
<th>Remarks</th>
</tr>
</thead>

<tbody>

<!-- Missing -->
<tr>
<td><b>Missing</b></td>
<td>data_1.csv</td>
<td>drop</td>
<td>R²=0.8057, MSE=650.447, MAE=18.708</td>
<td>Best performance (highest R², lowest MSE & MAE)</td>
</tr>



<!-- Continue ALL rows same format -->

<!-- Encoding -->
<tr>
<td><b>Encoding Value</b></td>
<td>data_1.csv</td>
<td>ordinal</td>
<td>R²=0.9393618092513336, ...</td>
<td>Best performance</td>
</tr>

<!-- Label Distribution -->
<tr>
<td><b>Label Distribution</b></td>
<td>data_1.csv</td>
<td>none</td>
<td>F1=0.6434 ...</td>
<td>High precision but low recall</td>
</tr>

<!-- Classification -->
<tr>
<td><b>Classification</b></td>
<td>data_4.csv</td>
<td>Logistic</td>
<td>Accuracy=0.99 ...</td>
<td>Best overall performance</td>
</tr>

<!-- Regression -->
<tr>
<td><b>Regression</b></td>
<td>data_1.csv</td>
<td>LINEAR</td>
<td>R2=0.9594 ...</td>
<td>Best performance</td>
</tr>

<!-- Scaling -->
<tr>
<td><b>Scaling</b></td>
<td>data_1.csv</td>
<td>STANDARD</td>
<td>R2=0.9675 ...</td>
<td>Best scaling method</td>
</tr>

</tbody>
</table>
</div>


---

## 📈 Summary of Best Strategies

| Category | Dataset | Best Strategy |
|----------|---------|--------------|
| Missing | data_1 | drop |
| Missing | data_2 | median |
| Missing | data_3 | knn |
| Missing | data_4 | ffill |
| Encoding | data_1 | ordinal |
| Encoding | data_2 | onehot |
| Classification | data_5 | KNN |
| Classification | data_6 | SVM |
| Classification | data_7 | TREE |
| Regression | data_1 | Linear |
| Regression | data_2 | TREE |
| Regression | data_3 | SVM |
| Scaling | data_1 | Standard |
| Scaling | data_2 | No Impact |
| Scaling | data_3 | Standard |

---

## 📌 Conclusion

The experimental analysis demonstrates that:

- Proper missing value handling significantly impacts regression performance.
- Encoding techniques affect datasets differently depending on feature structure.
- Class imbalance strategies require careful selection as high recall often reduces precision.
- SVM and Tree-based models frequently outperform other models in classification tasks.
- Feature scaling substantially improves regression performance in most datasets.

---

## 👨‍💻 Author
Janak Rokaya

Machine Learning Assignment  

---

