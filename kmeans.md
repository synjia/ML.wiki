手肘法优化
---
```
import matplotlib.pyplot as plt
SSE=[]
input_data2 = np.array(jnc_merge_copy2['part_count'] , np.float).reshape(-1, 1)
for k in range(2,9):
    estimator_k = KMeans(n_clusters=k)
    estimator_k.fit(input_data2)
    SSE.append(estimator_k.inertia_)
X=range(2,9)
plt.xlabel('k')
plt.ylabel('SSE')
plt.plot(X, SSE, 'o-')
plt.show()
```

**********************************
轮廓系数法优化
---
```
from sklearn.metrics import silhouette_score
import matplotlib.pyplot as plt
Scores=[]
for kk in range(2,9):
    estimator_kk = KMeans(n_clusters=kk)
    estimator_kk.fit(input_data2)
    Scores.append(silhouette_score(input_data2, estimator_kk.labels_, metric='euclidean'))
X=range(2,9)
plt.xlabel('kk')
plt.ylabel('Scores')
plt.plot(X, Scores, 'o-')
plt.show()
```

**********************************
ln预处理
---
```
jnc_merge_copy3=jnc_merge.copy()
jnc_merge_copy3['hb_days']=jnc_merge_copy3['hb_days']+1
log_input_data3=np.array(jnc_merge_copy3['hb_days'],np.float).reshape(-1,1)
log_input_data3=np.log(log_input_data3)
forkinrange(3,9):
print(k)
estimator_kln=KMeans(n_clusters=k)
estimator_kln.fit(log_input_data3)
foriinrange(0,k):
print(str(np.exp(min(log_input_data3[estimator_kln.labels_==i]))-1)+'->'+str(np.exp(max(log_input_data3[estimator_kln.labels_==i]))-1)+'total:'+str(len(log_input_data3[estimator_kln.labels_==i])))


jnc_merge_copy3['holiday_hb_days']=jnc_merge_copy3['holiday_hb_days']+1
holiday_log_input_data3=np.array(jnc_merge_copy3['holiday_hb_days'],np.float).reshape(-1,1)
holiday_log_input_data3=np.log(holiday_log_input_data3)
forkinrange(3,9):
print(k)
holiday_estimator_kln=KMeans(n_clusters=k)
holiday_estimator_kln.fit(holiday_log_input_data3)
foriinrange(0,k):
print(str(np.exp(min(holiday_log_input_data3[holiday_estimator_kln.labels_==i]))-1)+'->'+str(np.exp(max(holiday_log_input_data3[holiday_estimator_kln.labels_==i]))-1)+'total:'+str(len(holiday_log_input_data3[holiday_estimator_kln.labels_==i])))

```