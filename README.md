# Know Where Photos Don't

**A Place-Knowledge Prior for Image Geolocation**


---


![World map of inhabited 71 km cells coloured by number of MP-16 training photographers](static/fig_scarcity_teaser.png)

## About the paper

Image geolocators learn from geotagged photos, and those photos cover the world unevenly. In MP-16, the standard training set, 28% of inhabited 71 km cells contain no photos and 59% have at most five photographers. A gazetteer such as GeoNames has no such gap: every inhabited cell comes with a named place, region and country.

We turn that knowledge into a training-free prior. CLIP matches the query photo against GeoNames descriptions of 15,850 inhabited cells, and the resulting distribution re-scores the candidates that any geolocator already proposes. It uses no geotagged training photos and needs no retraining; a few hyperparameters per model are tuned on a labeled validation split.

- Across four geolocator families (GeoCLIP, G3, GeoRanker and the OSV-5M baseline) and five test sets, it significantly improves 31 of 38 comparisons and never significantly hurts at 200 km or beyond.
- On held-out photos from sparse cells, it adds 2.1 to 11.5 points of accuracy at 750 km.
- Ablations show that the gain comes from the correct place names rather than a population prior.

We will release coverage-stratified test splits (Sparse-YFCC and Dense-YFCC) and a leakage audit of YFCC4k.



## Citation

```bibtex
@article{dissanayake2026knowwhere,
  title   = {Know Where Photos Don't: A Place-Knowledge Prior for Image Geolocation},
  author  = {Dissanayake, Dinura and Patel, Vishal M.},
  journal = {arXiv preprint},
  year    = {2026}
}
```
