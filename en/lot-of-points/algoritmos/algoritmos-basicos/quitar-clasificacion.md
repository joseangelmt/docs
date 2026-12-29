# Remove classification
<!-- id: lot-of-points-quitar-clasificacion -->
<!-- origen: b11140a7763491e7dd3f4921a3fd0b396937ce60 -->

**Remove classification**, in **Utilities** on **Point classification**, assigns class 1 to processed points. It needs no parameters. The button requires a cloud with an edit log and original-file indices.

The command chooses open clouds meeting both conditions, including hidden and remote ones. It writes the reason for skipping each cloud to **Output**. The calculation preserves other attributes and excludes deleted points.

A call changing classes adds a history event. Points already in class 1 do not count as reclassified. Output states “Remove classification: *n* points go to class 1 in *k* clouds.” Click **Undo** on the title bar to undo the committed event.

| Feature | Value |
|---|---|
| Core side | 1000 cloud units. |
| Overlap width | 0 cloud units. |
| Concurrent tiles | Yes. |
| Required additional attributes | None. |

The identifier is `lop.example.remove_classification`. Code is in `Sdk/example/remove_classification.cpp`; cloud selection is in the `editable_cloud_ids_with_original_point_indices` function of `Sdk/example/register.cpp`.
