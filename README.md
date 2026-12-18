import sqlite3
import numpy as np
import pandas as pd
import matplotlib.pyplot as plt
from scipy import stats

mkt = pd.read_csv("marketing_daily.csv", parse_dates=["date"])
con = sqlite3.connect("shopdee_w2.db")

mkt["month"] = mkt["date"].dt.month
print(mkt.shape)   # ควรได้ (90, 7)
print(mkt.head())
