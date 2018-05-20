# Processing Extended CSV XML Downloads

When using the WOUDC [Data Search / Download](https://woudc.org/data/explore.php) interface, The `ExtendedCSV` download option will provide a zip file with a single XML document consisting of 1..n XML elements representative of each Extended CSV file.

Below are examples of processing the XML to access the Extended CSV payload:

Python
```python
import sys
from xml.etree import ElementTree as etree

if len(sys.argv) < 2:
    print('Usage: {} <woudc_xml>'.format(sys.argv[0]))
    sys.exit()

exml = etree.parse(sys.argv[1])

for ecsv in exml.findall('.//{https://woudc.org/woudc}extended_csv'):
    ecsv_string = ecsv.text
    # process Extended CSV
```

Ruby
```ruby
require 'rexml/document'
include REXML

if ARGV.empty?
    puts "Usage: #{__FILE__} <woudc_xml>"
    exit(1)
end

xmlfile = File.new(ARGV[0])
xmldoc = Document.new(xmlfile)

xmldoc.elements.each("//woudc:extended_csv"){
    |e| ecsv_string = e.text
    # process Extended CSV
}
```

Perl
```perl
use strict;
use warnings;
use XML::LibXML;

if ($#ARGV + 1 < 1) {
    die "Usage: $0 <woudc_xml>\n";
}

my $xml = shift @ARGV;

my $parser = XML::LibXML->new();
my $xmldoc = $parser->parse_file($xml);

$parser->parse_file($xml);;

for my $ecsv ($xmldoc->findnodes("//woudc:extended_csv")) {
    my $ecsv_string = $ecsv->textContent();
    # process Extended CSV
}
```
