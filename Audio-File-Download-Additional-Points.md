# Review README First
Before reviewing this page, we recommend reading the [README](https://github.com/ghrgriner/wikwork/blob/main/README.md) of this repository.

# Audio File Download Additional Points
The package allows users to select audio files for download along with
tools to help them decide which files to download. The process is designed
to be a multi-step process. For motivation, consider the following
examples from the German wiktionary:

- The word 'Blut' has three pronunciations uploaded, two by speakers raised
in Germany and one by speaker raised in Austria, and the three
pronunciations are released under three different open source licenses.

- The page for the word 'operieren' has 14 pronunciations uploaded. Two of
these are pronunciations of the word itself, and 12 are phrases using the
word.

- Most common words ending in '-ig' have at least two pronunciations
uploaded, one presenting the ending pronounced as '-ik' [IPA: -ɪk] and the
other with the ending pronounced as '-isch' [IPA: -ɪç]).

An example workflow is described below. The example presents parameters
from the `wrapper.words_wrapper` method, but the methods from the
`AudioFile` and `Headword` classes can also be called directly. See the
package docstrings for additional details.

1. User identifies for which 'words' they want audios. These are passed
to the wrapper by in a file where the filename is specified in the
`input_words_filename` parameter. The file should have a header of `Word`
as the first line with each word to look up on a subsequent line. Here
'word' refers to a page in the Wiktionary for a given headword, i.e., the
page at `https://[lang].wiktionary.org/wiki/[word]`. This could also be a
phrase, but 'word' is used throughout for simplicity. An
`io_options.IOOptions` object created with `audio_out_mode = NO_OUTPUT`
(the default) is also passed to the wrapper to specify that audio files
should not yet be downloaded.

2. The program downloads information about each word and audio file.
Summary information is stored in files with names specified by the user in
the `output_audios_filename` parameter (one record per audio file) and the
`output_words_filename` parameter (one record per word). Users can review
these files as well as the HTML and wikitext for each word and audio file
to determine which audio files they want to keep. Users can rerun steps (1)
and (2) as desired and pass a custom sort function to the wrapper to make
selection easier (i.e., so the user can sort by the desired features and
then just select the first word after sorting (`word_counter == 1` in the
output file), assuming the first word meets the desired criteria. The
package creates potentially useful attributes for each file such as
`headword` (a boolean indicator that the audio pronounces only the word,
rather than an expression containing the word), and probable licenses,
authors, and attributions (when different from the author) in the
`prob_licenses`, `prob_authors`, and `prob_attribs` attributes,
respectively. See `AudioFile` and `AudioFile.parse_audio_wikitext()`
documentation for additional details, but note that if the default
parser is used, the parsing may not extract the information correctly, and
users should review the wikitext and/or HTML in Step 4 to confirm the
license, author, and/or attribution was extracted correctly.

3. The user can then take the output file that is one record per audio
file and set the `request_status` column to `Y` or `N` to indicate
whether the desired file should be downloaded. This can be passed back to
the wrapper. The user can also specify `output_wikitext_filename` when
calling the wrapper and the wikitext for all requested audios will be
output to a single file, along with the probable authors, probable
licenses, and probable attributions extracted by the parser.

4. The wrapper will still not download the audio files (because the
`io_options.IOOptions` object still has `audio_out_mode = NOOUTPUT`).
However, the wrapper will now copy the HTML and wikitext output for the
selected files to the `fnsphtmlr` and `fnspwtxtr` directories of the
`output_dir` specified for more thorough review by the user. The
`output_wikitext_filename` described in Step 3 will also be generated for
review.

5. The user can now update the `audio_out_mode` attribute of the
`io_options.IOOptions` object to either `OVERWRITE` (to overwrite if the
requested audio file already exists) or `NO_OVERWRITE` and rerun the
wrapper. The requested files will then be downloaded. The download status
for each file is stored in the generated summary files specified by
`output_audios_filename` and `output_words_filename`.

