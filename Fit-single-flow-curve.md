In this page we report a good practice example on how to fit a single flow curve.

Main points:

* Define a Boolean mask to filter the data
* Pass data and weights to the lmfit.model.fit function to make data range selection as concise as possible 
* Implement a data selection algorithm

```python
import rheofit
import lmfit
import pybroom as pb
import matplotlib.pyplot as plt
import pandas as pd
```

```python
data=rheofit.rheodata.example_emulsion()
min_shear_rate=0
max_shear_rate=10000
mask=(data['Shear rate']>=min_shear_rate) & (data['Shear rate']<=max_shear_rate)
model=rheofit.models.HB_model
res_fit=model.fit(data['Stress'],x=data['Shear rate'],weights=1/(0.1*data[mask]['Stress']),nan_policy='omit')
```

```python
res_fit.plot_fit(ax_kws={'yscale':'log','xscale':'log'},xlabel='Shear rate [1/s]',ylabel='Stress [Pa]', yerr=False)
```

![image](https://user-images.githubusercontent.com/5448255/79388084-b9304300-7f3a-11ea-9431-04f23664a2b2.png)

```python
data=rheofit.rheodata.example_emulsion()
min_shear_rate=1
max_shear_rate=10000
mask=(data['Shear rate']>=min_shear_rate) & (data['Shear rate']<=max_shear_rate)
model=rheofit.models.HB_model
res_fit=model.fit(data['Stress'],x=data['Shear rate'],weights=1/(0.1*data[mask]['Stress']),nan_policy='omit')
```

![image](https://user-images.githubusercontent.com/5448255/79388003-9d2ca180-7f3a-11ea-8c74-12f8945bd76c.png)

```python
pb.tidy({'example_data':res_fit})
```
![image](https://user-images.githubusercontent.com/5448255/79388629-a4a07a80-7f3b-11ea-9fcd-8bf154da3862.png)

```python
data=rheofit.rheodata.example_emulsion()
model=rheofit.models.TC_model

min_shear_rate=0
max_shear_rate=10000

mask=(data['Shear rate']>=min_shear_rate) & (data['Shear rate']<=max_shear_rate)

res_fit=model.fit(data['Stress'],x=data['Shear rate'],weights=1/(0.1*data[mask]['Stress']),nan_policy='omit')

while res_fit.params['TC_gammadot_crit'].value> min(data[mask]['Shear rate']):
    min_shear_rate=res_fit.params['TC_gammadot_crit'].value
    max_shear_rate=10000
    mask=(data['Shear rate']>=min_shear_rate) & (data['Shear rate']<=max_shear_rate)
    res_fit=model.fit(data['Stress'],x=data['Shear rate'],weights=1/(0.1*data[mask]['Stress']),nan_policy='omit')
    
display(pb.tidy({'example_data': res_fit}))
res_fit.plot_fit(ax_kws={'yscale':'log','xscale':'log'},xlabel='Shear rate [1/s]',ylabel='Stress [Pa]', yerr=False);
```
![image](https://user-images.githubusercontent.com/5448255/79391845-488c2500-7f40-11ea-9e03-4e3acf8dc1ad.png)
