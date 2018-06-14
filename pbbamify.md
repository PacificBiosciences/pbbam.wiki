
![](https://github.com/pbjd/img/blob/master/pbbamify_flow.png)

    Usage: pbbamify [options] <ref.fa> <pb.bam>|<pb.fofn>|<pb.xml>
  
    pbbamify converts an arbitray aligned BAM file to a PacBio-compatible BAM
    file.Input BAM file is read from a file or stdin, the raw-reads PacBio BAM is
    givenas a parameter, and BAM output is written to stdout.
    
    Options:
      -h, --help            show this help message and exit
      --version             show program's version number and exit
  
      Options:
                            Reference used to align the input.
        --input=STR         The aligned non-PacBio BAM file. If not provided, stdin
                            will be used as input.
        --output=STR        Path to the output BAM file. If not specified, output
                            will be to the stdout.
        --verbose-level=INT
                            Specifies the level of info which will be output
                            produced onstderr. 0 turns all output off, 1 outputs
                            only warnings, while levels 2 and above outputs a status
                            message every 1000000 (2), 100000 (3), 1000 (4), 100
                            (5), 10 (6) and 1 (7) reads.
                            A PacBio BAM file containing raw reads.

Example Usage:

    pbbamify --input=alignments.bam --output=alignments.pb.bam reference.fa rawreads.subreads.bam