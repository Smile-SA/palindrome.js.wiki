# 1\. Negative values handling

Methods are aimed to be provided in this issue to display both negative and positive values while preserving visual logic.

![image.png](uploads/c195c5a663cf23a6d4d88b8c537e72f8/image.png){width="529" height="320"}

A specific use case, **`dc_negativeValuesConfiguration`**, was developed where some negative and positive values were introduced.

A configurable distance **`negativeValuesMagnifier`** between negative and positive values was introduced to allow for differentiation between them.

![image](uploads/e75bc86bd8988da47849ccbb16c00267/image.png){width="493" height="283"}

# 2\. Metrics direction

The use case **`dc_MetricDirectionConfiguration`** has been incorporated.

For each metric in the initial layer, the **`metricDirection`** key is set to "ascending", indicating that higher values are preferable.

The concept is that when **`metricDirection`** is set to "ascending", color inversion occurs. By default, it is set to "descending", indicating that lower values are preferable.

```javascript
{
        "systemMetrics": {
            "metrics": {
                "cpu": {
                    "label": "CPU",
                    "unit": "cycle / seconds",
                    "min": 100,
                    "med": 500,
                    "max": 1000,
                    "current": 1000,
                    "metricDirection": "ascending"
                },
                "ram": {
                    "label": "RAM",
                    "unit": "GB",
                    "min": 160,
                    "med": 640,
                    "max": 1280,
                    "current": 1280,
                    "metricDirection": "ascending"
                },
                "gpu": {
                    "label": "GPU",
                    "unit": "GB",
                    "min": 160,
                    "med": 640,
                    "max": 1280,
                    "current": 1280,
                    "metricDirection": "ascending"
                },
            },
            "layer": {
                "systemMetrics-layer": {
                    "label": "System metrics",
                },
            },
        },
        "qosMetrics": {
            "metrics": {
                "throughput": {
                    "label": "throughput",
                    "unit": "cycle / seconds",
                    "min": 100,
                    "med": 500,
                    "max": 1000,
                    "current": 1000
                },
                "availability": {
                    "label": "availability",
                    "unit": "GB",
                    "min": 160,
                    "med": 640,
                    "max": 1280,
                    "current": 1280
                },
                "inboundLatency": {
                    "label": "inboundLatency",
                    "unit": "GB",
                    "min": 120,
                    "med": 640,
                    "max": 1280,
                    "current": 1280
                }
            },
            "layer": {
                "qosMetrics-layer": {
                    "label": "Qos metrics",
                }
            }
        }
    }
```

The data structure described above gives this final result:

![image](uploads/b880d1b8ae4e4f67b6911e9a65854fa6/image.png){width="548" height="283"}

# 2\. Metrics states

We have implemented a states system, allowing retrieval of not only numerical values but also states from Palindrome.js.

A new use case called **`dcMetricStates`** has been created to demonstrate metric states.

Instead of using "min", "med", "max", and "current" keys, metrics values are now represented by keys such as "bad", "not bad", "good", "very good", and "current" as shown in the data structure below:

```javascript
{
        "systemMetrics": {
            "metrics": {
                "cpu": {
                    "label": "CPU",
                    "unit": "cycle / seconds",
                    "bad": 100,
                    "not bad": 200,
                    "good": 500,
                    "very good": 1000,
                    "current": 100,
                    "metricDirection": "ascending"
                },
                "ram": {
                    "label": "RAM",
                    "unit": "GB",
                    "bad": 160,
                    "not bad": 200,
                    "good": 640,
                    "very good": 1280,
                    "current": 200,
                    "metricDirection": "ascending"
                },
                "gpu": {
                    "label": "GPU",
                    "unit": "GB",
                    "bad": 160,
                    "good": 640,
                    "very good": 1280,
                    "current": 640,
                    "metricDirection": "ascending"
                },
                "storage": {
                    "label": "Storage",
                    "unit": "GB",
                    "bad": 102,
                    "good": 512,
                    "very good": 1024,
                    "current": 1024,
                    "metricDirection": "ascending"
                },
                "bandwidth": {
                    "label": "Bandwidth",
                    "unit": "MB / seconds",
                    "bad": 102,
                    "good": 512,
                    "very good": 1024,
                    "current": 1024,
                    "metricDirection": "ascending"
                }
            },
            "layer": {
                "systemMetrics-layer": {
                    "label": "System metrics",
                    "layerMetricsUnits": "something",
                },
            },
        },
        "qosMetrics": {
            "metrics": {
                "throughput": {
                    "label": "throughput",
                    "unit": "cycle / seconds",
                    "bad": 100,
                    "not bad": 200,
                    "good": 500,
                    "very good": 1000,
                    "current": 110,
                    "metricDirection": "ascending"
                },
                "availability": {
                    "label": "availability",
                    "unit": "GB",
                    "bad": 160,
                    "not bad": 200,
                    "good": 640,
                    "very good": 1280,
                    "current": 250,
                    "metricDirection": "ascending"
                },
                "inboundLatency": {
                    "label": "inboundLatency",
                    "unit": "GB",
                    "bad": 120,
                    "not bad": 200,
                    "good": 640,
                    "very good": 1280,
                    "current": 650,
                    "metricDirection": "ascending"
                },
                "outboundLatency": {
                    "label": "outboundLatency",
                    "unit": "GB",
                    "bad": 102,
                    "not bad": 200,
                    "good": 512,
                    "very good": 1024,
                    "current": 800,
                    "metricDirection": "ascending"
                },
                "ioSpeed": {
                    "label": "ioSpeed",
                    "unit": "MB / seconds",
                    "bad": 102,
                    "not bad": 200,
                    "good": 512,
                    "very good": 1024,
                    "current": 450,
                    "metricDirection": "ascending"
                }
            },
            "layer": {
                "qosMetrics-layer": {
                    "label": "Qos metrics",
                    "layerMetricsUnits": "something",
                }
            }
        }
    }
```

Regardless of the input keys used by the user in the data structure, the minimum, median, and maximum values are calculated automatically. The "min" value is determined as the minimum among the user-defined keys "bad", "not bad", "good", "very good", etc., and the same applies to the maximum value.

![image](uploads/daf489b60f1d0281a4a8d72713538cfa/image.png){width="538" height="295"}