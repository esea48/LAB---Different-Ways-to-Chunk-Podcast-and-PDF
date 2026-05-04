# Lab Summary: Chunking Strategies for RAG Pipelines

For this lab, I tested three different ways to split the EU AI Act guidelines
PDF into smaller pieces so an AI system can search through them more
effectively. The first method, fixed-size splitting, cuts the text every set
number of characters regardless of where a sentence ends, which is simple to
set up but often breaks sentences in half and produces inconsistent results. The
second method, recursive splitting, tries to break at natural stopping points
like paragraph or sentence endings first, and only does a hard cut as a last
resort, which kept the chunks much more readable and meaningful — making it the
clear winner for structured documents like PDFs, with a chunk size of 1000 and
an overlap of 200. The third method, token-based splitting, counts tokens
instead of characters (tokens being the units AI models use to measure text),
which gives precise control over memory limits but ignores sentence boundaries
entirely, so it works best as a complement to recursive splitting rather than a
standalone approach. Overall, recursive splitting produced the highest quality
chunks for this document, and I would pair it with token-based splitting only
when staying within a strict model memory limit is required.