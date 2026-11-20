# Audiveris for Arabic music: the Nawtara version

This is the source of the modified Audiveris that the Nawtara service
(https://nawtara.com) runs to read photographed and scanned sheet music.
It is published under the same licence as Audiveris itself, the GNU Affero
General Public License v3.0 (see `LICENSE`), as that licence requires of a
modified version offered to users over a network.

- **Based on:** Audiveris, https://github.com/Audiveris/audiveris, commit
  `7a36078e7ba0c006052c1f661b949cf9b729f505`. Audiveris is © Hervé Bitteur
  and the Audiveris contributors.
- **Modified by:** Soufiane Bouziane (Nawtara), 2026.
- **Contact:** legal@nawtara.com

## What was changed, and when

The changes teach Audiveris the accidentals of Arabic music notation
(quarter-tone flats and sharps, in the body of a piece and in key
signatures) and improve its reading of scanned and photographed pages.

Modified from 2026-09-04. Latest change: 2026-11-20 (comments only; the code is that of 2026-11-14). Each version the
Nawtara service has run is a tagged commit of this repository (tags
`v2026.09.25` to `v2026.11.14`).

Files modified or added (all under `app/`):

- `app/build.gradle`
- `app/src/main/java/org/audiveris/omr/WellKnowns.java`
- `app/src/main/java/org/audiveris/omr/glyph/GlyphCluster.java`
- `app/src/main/java/org/audiveris/omr/glyph/Shape.java`
- `app/src/main/java/org/audiveris/omr/glyph/ShapeSet.java`
- `app/src/main/java/org/audiveris/omr/run/RunTable.java`
- `app/src/main/java/org/audiveris/omr/score/MusicXML.java`
- `app/src/main/java/org/audiveris/omr/score/PartwiseBuilder.java`
- `app/src/main/java/org/audiveris/omr/sheet/Book.java`
- `app/src/main/java/org/audiveris/omr/sheet/ScaleBuilder.java`
- `app/src/main/java/org/audiveris/omr/sheet/SheetStub.java`
- `app/src/main/java/org/audiveris/omr/sheet/beam/BeamHookBorders.java`
- `app/src/main/java/org/audiveris/omr/sheet/beam/BeamStructure.java`
- `app/src/main/java/org/audiveris/omr/sheet/beam/BeamsBuilder.java`
- `app/src/main/java/org/audiveris/omr/sheet/beam/MultipleRestSerifs.java`
- `app/src/main/java/org/audiveris/omr/sheet/beam/MultipleRestsBuilder.java`
- `app/src/main/java/org/audiveris/omr/sheet/clef/ClefBuilder.java`
- `app/src/main/java/org/audiveris/omr/sheet/grid/BarAccidentalInk.java`
- `app/src/main/java/org/audiveris/omr/sheet/grid/ClustersRetriever.java`
- `app/src/main/java/org/audiveris/omr/sheet/grid/LinesRetriever.java`
- `app/src/main/java/org/audiveris/omr/sheet/grid/ShortStaffCheck.java`
- `app/src/main/java/org/audiveris/omr/sheet/grid/StaffProjectionRange.java`
- `app/src/main/java/org/audiveris/omr/sheet/grid/StaffProjector.java`
- `app/src/main/java/org/audiveris/omr/sheet/header/HeadersStep.java`
- `app/src/main/java/org/audiveris/omr/sheet/key/KeyBuilder.java`
- `app/src/main/java/org/audiveris/omr/sheet/key/KeyExtractor.java`
- `app/src/main/java/org/audiveris/omr/sheet/ledger/LedgersPostAnalysis.java`
- `app/src/main/java/org/audiveris/omr/sheet/stem/BeamLinker.java`
- `app/src/main/java/org/audiveris/omr/sheet/symbol/DotFactory.java`
- `app/src/main/java/org/audiveris/omr/sheet/symbol/InterFactory.java`
- `app/src/main/java/org/audiveris/omr/sheet/symbol/MixedKeyOwnership.java`
- `app/src/main/java/org/audiveris/omr/sheet/symbol/SplitRestRecovery.java`
- `app/src/main/java/org/audiveris/omr/sheet/symbol/StackedFlagTemplate.java`
- `app/src/main/java/org/audiveris/omr/sheet/symbol/StemFlagFragments.java`
- `app/src/main/java/org/audiveris/omr/sheet/symbol/SymbolsBuilder.java`
- `app/src/main/java/org/audiveris/omr/sheet/symbol/SymbolsLinker.java`
- `app/src/main/java/org/audiveris/omr/sheet/symbol/SymbolsStep.java`
- `app/src/main/java/org/audiveris/omr/sheet/symbol/TiedDotRecovery.java`
- `app/src/main/java/org/audiveris/omr/sheet/symbol/TupletFragments.java`
- `app/src/main/java/org/audiveris/omr/sheet/time/BarlineTime.java`
- `app/src/main/java/org/audiveris/omr/sheet/time/HeaderTimeBuilder.java`
- `app/src/main/java/org/audiveris/omr/sheet/time/HeaderTimeColumn.java`
- `app/src/main/java/org/audiveris/omr/sheet/time/TimeBuilder.java`
- `app/src/main/java/org/audiveris/omr/sheet/time/TimeColumn.java`
- `app/src/main/java/org/audiveris/omr/sheet/time/TwoDigitTime.java`
- `app/src/main/java/org/audiveris/omr/sig/inter/AbstractFlagInter.java`
- `app/src/main/java/org/audiveris/omr/sig/inter/AbstractPitchedInter.java`
- `app/src/main/java/org/audiveris/omr/sig/inter/AlterInter.java`
- `app/src/main/java/org/audiveris/omr/sig/inter/HeadInter.java`
- `app/src/main/java/org/audiveris/omr/sig/inter/KeyAlterInter.java`
- `app/src/main/java/org/audiveris/omr/sig/inter/KeyInter.java`
- `app/src/main/java/org/audiveris/omr/sig/inter/RestInter.java`
- `app/src/main/java/org/audiveris/omr/sig/inter/SmallChordInter.java`
- `app/src/main/java/org/audiveris/omr/sig/inter/TimeNumberInter.java`
- `app/src/main/java/org/audiveris/omr/text/tesseract/TesseractOrder.java`
- `app/src/test/java/org/audiveris/omr/glyph/GlyphClusterTest.java`
- `app/src/test/java/org/audiveris/omr/score/MusicXMLTest.java`
- `app/src/test/java/org/audiveris/omr/sheet/BookNoMusicTest.java`
- `app/src/test/java/org/audiveris/omr/sheet/beam/BeamHookBordersTest.java`
- `app/src/test/java/org/audiveris/omr/sheet/beam/MultipleRestSerifsTest.java`
- `app/src/test/java/org/audiveris/omr/sheet/grid/BarAccidentalInkTest.java`
- `app/src/test/java/org/audiveris/omr/sheet/grid/ShortStaffCheckTest.java`
- `app/src/test/java/org/audiveris/omr/sheet/grid/StaffProjectionRangeTest.java`
- `app/src/test/java/org/audiveris/omr/sheet/symbol/ClefBeforeMusicTest.java`
- `app/src/test/java/org/audiveris/omr/sheet/symbol/MirroredFlatTest.java`
- `app/src/test/java/org/audiveris/omr/sheet/symbol/MixedKeyOwnershipTest.java`
- `app/src/test/java/org/audiveris/omr/sheet/symbol/NarrowQuarterSharpWidthTest.java`
- `app/src/test/java/org/audiveris/omr/sheet/symbol/RestWithoutBowlTest.java`
- `app/src/test/java/org/audiveris/omr/sheet/symbol/SplitRestRecoveryTest.java`
- `app/src/test/java/org/audiveris/omr/sheet/symbol/StackedFlagTemplateTest.java`
- `app/src/test/java/org/audiveris/omr/sheet/symbol/StemFlagFragmentsTest.java`
- `app/src/test/java/org/audiveris/omr/sheet/symbol/SymbolsBuilderTest.java`
- `app/src/test/java/org/audiveris/omr/sheet/symbol/SymbolsStepTest.java`
- `app/src/test/java/org/audiveris/omr/sheet/symbol/TiedDotRecoveryTest.java`
- `app/src/test/java/org/audiveris/omr/sheet/symbol/TupletFragmentsTest.java`
- `app/src/test/java/org/audiveris/omr/sheet/symbol/WideQuarterFlatBowlTest.java`
- `app/src/test/java/org/audiveris/omr/sheet/time/BarlineTimeTest.java`
- `app/src/test/java/org/audiveris/omr/sheet/time/TwoDigitTimeTest.java`
- `app/src/test/java/org/audiveris/omr/sig/inter/AlterLinkPointTest.java`
- `app/src/test/java/org/audiveris/omr/sig/inter/ArabicKeyShapeTest.java`
- `app/src/test/java/org/audiveris/omr/sig/inter/RestBridgeTest.java`

Everything else is Audiveris as published upstream at the commit above.

## Building

Exactly as Audiveris: with a Java 25 JDK,

    ./gradlew :app:installDist

The runnable distribution is then in `app/build/install/app/`. For text
recognition Audiveris uses Tesseract language data, which Nawtara takes
from https://github.com/tesseract-ocr/tessdata (Apache 2.0), commit
`ced78752cc61322fb554c280d13360b35b8684e4`: `ara.traineddata` and
`eng.traineddata`.
