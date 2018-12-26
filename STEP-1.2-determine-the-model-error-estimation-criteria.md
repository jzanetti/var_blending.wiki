# Determine the model error estimation criteria
In the blending scheme, the quality of the blended analysis is usually dependent on several criteria (these criteria are obtained from some sensitivity studies in New Zealand):

## 1.2.1 It would be good if the background is mostly dry:

In the codes, there are two things to be considered to meet this criteria:

* the ratio of the large scale information in dBZ
* the ratio of rainfall areas over lands

### 1.2.2 the ratio of the large scale information in dBZ
**a.** Obtain the column maximum dBZ:

    mdbz = getvar(ncfile, 'mdbz').values

**b.** Obtain the power along latitude using Welch's method:

    for i in range(0, data_shape[0]):
        cur_dbz = mdbz[i, :]
        model_power_along_lat.append(signal.welch(
            cur_dbz, nperseg=data_shape[1])[1])
