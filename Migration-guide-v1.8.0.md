# Layout parameter shiftFeedersPosition removed

In this release `shiftFeedersPosition` parameter of `LayoutParameter` and the related getters and setters have been removed.
In order to deal with labels overlapping each other, you can use `LayoutParameter.setLabelDiagonal(true)` instead, together with `LayoutParameter.setAngleLabelShift()` to change the label default rotation angle.