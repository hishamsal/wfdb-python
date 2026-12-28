**Handle gaps when searching for missed beats**
  With ``fill_missed=True``, ``correct_beats`` now searches the finite samples
  in each window for the largest deflection and skips windows with no finite
  samples.
