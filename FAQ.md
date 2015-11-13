<table>

<tr>
<th>Question</th><th>Answer</th>
</tr>

<tr>
<td>Standalone AutoCSA has failed with an exception but I don't understand it</td>
<td><p>There are many possible causes of an exception and we are aware that some error messages may not be informative. If you encounter such a problem we would like to improve these messages. To do this we require the following information: <p/>
<p>
<ol>
<li>An example file name for both variant and reference AB1 files  
<li>The standaloneCsa.properties file  
<li>The amplimer.properties file  
</ol>
<p/>
<p>
Please send this information to <a href="mailto:cgpit@sanger.ac.uk">cgpit@sanger.ac.uk<a/> with a subject of 'REQUEST: Unhelpful exception'.</p></td>
</tr>

<tr>
<td><p>Standalone AutoCSA has failed with the following exception; org.biojava.bio.symbol.IllegalSymbolException: Can't decode token ? into DNA (where ? is not one of A,C,G,T,N) this can occur as some basecalling programs use non ACGTN characters in their basecall.</p></td>
<td><p>The only solution in this case is to replace the non ACGTN characters in the basecall held within the ab1 trace file. This may be accomplished with the following perl code which should be run from the command line (n.b. requires the ABIF perl module available from <a href="https://metacpan.org/pod/Bio::Trace::ABIF">CPAN</a>).<p/>
<code>
ls *.ab1 | perl -MABIF -ne 'print; chomp; $abif = Bio::Trace::ABIF->new(); $abif->open_abif($_,1); $seq = $abif->sequence; $seq =~ tr/ACGT/N/c; $abif->write_tag('PBAS', $_,\$seq) for 1,2; $abif->close_abif;'</code></p> 
<p>Thanks to Avishay Vaknin (Compugen) for this solution.</p></td>
</tr>

<tr>
<td>Standalone AutoCSA has failed with the following exception;
<code>WARN uk.ac.sanger.cgp.autocsa.util.ConvertTrace - Caught IOException: .\resources\mobCorrFiles\KB_3730_POP7_BDTv3.mob (The system cannot find the file specified)
WARN uk.ac.sanger.cgp.autocsa.util.ConvertTrace - mobilityCorrect: problem reading mobfile</code></td>
<td>The problem here is that autoCSA cannot locate the required Mobility Correction datafile as set in your ab1 trace files. We have included a Mobility Correction file as used by our systems (DT3730POP7=BDv3.mob), you can copy this file to the file required on your system (in directory .\resources\mobCorrFiles), with; 
cp "DT3730POP7=BDv3.mob" "KB_3730_POP7_BDTv3.mob" (in this case but probably a different filename in you case).</td>
</tr>

</table>


