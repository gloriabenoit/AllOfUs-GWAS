# Assembling results

Most variants won't have a computed value, we can remove those before combining results.

```python
df.filter(pl.col("ERRCODE") == ".")
```

```bash
awk -F"\t" -v var="\." '$17~var{print $0}' $filename >> $out
```
