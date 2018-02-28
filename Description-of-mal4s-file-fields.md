---
Example line:
---
`1|Pink Elephants|A|alpha/beta/example.com|C638EE|pinkelephant|This is an example|Give me more fields`

*** Hover over table cells for added info***

<TABLE>
	<TR>
		<TD>
			<SPAN title="This field controls the timing of new items appearing in the display. With date-format set, this displays as the date on screen and is converted as a unix time stamp">
				<B>INDEX</B>
			</SPAN>
		</TD>
		<TD>
			<SPAN title="This is the name of the host plotter which is optionally displayed above the plotter">
				<B>Plotter</B>
			</SPAN>
		</TD>
		<TD>
			<SPAN title="This can be A for Add, M for Modified, or D for Delete.  For many puposes, A will be the only action used.">
				<B>Action</B>
			</SPAN>
		</TD>
		<TD>
			<SPAN title="This creates the branching, and may contain several elements separated by a /.  There is no set limit on the number of branching fields.">
				<B>Branching fields</B>
			</SPAN>
		</TD>
		<TD>
			<SPAN title="This forms the leaf and appears as an orb at the end of the final branch">
				<B>Host(.tld)</B>
			</SPAN>
		</TD>
	<TR>
		<TD>
			<TABLE>
				<TR>
					<TD>
						<SPAN title="Not Addressable">N/A</SPAN>
					</TD>
				</TR>
				<TR>
					<TD>1</TD>
				</TR>
			</TABLE>
		</TD>
		<TD>
			<TABLE>
				<TR>
					<TD>plotter</TD>
				</TR>
				<TR>
					<TD>Pink Elephants</TD>
				</TR>
			</TABLE>
		<TD>
			<TABLE>
				<TR>
					<TD>
						<SPAN title="Not Addressable">N/A</SPAN>
					</TD>
				</TR>
				<TR>
					<TD>A</TD>
				</TR>
			</TABLE>
		</TD>
		<TD>
			<TABLE>
				<TR>
					<TD>
						<SPAN title="b for branching, 1 for the first element">b1</SPAN>
					</TD>
					<TD>
						<SPAN title="b for branching, 2 for the second element">b2</SPAN>
					</TD>
				<TR>
					<TD>alpha</TD>
					<TD>beta</TD>
				</TR>
			</TABLE>
		</TD>
		<TD>
			<TABLE>
				<TR>
					<TD>host</TD>
					<TD>
						<SPAN title="No magic here, this is simply the characters following the last dot in host">tld</SPAN>
					</TD>
				</TR>
				<TR>
					<TD>example.com</TD>
					<TD>com</TD>
				</TR>
			</TABLE>
		</TD>
	</TR>
</TABLE>

<TABLE>
	<TR>
		<TD>
			<SPAN title="This HEX value sets the color of the orb representing host."><B>Color</B></SPAN>
		</TD>
		<TD>
			<SPAN title='Matched to the image name.  The value "pinkelephant" will match a file named pinkelephant.png, pinkelephant.jpg, or pinkelephant.jpeg'>
				<B>Plotter Image</B>
			</SPAN>
		</TD>
		<TD>
			<SPAN title="There is no set limit to the number of non-branching fields on a line.  Non-Branching fields may be used for storing information that can be addressed as text fields, key fields, image name, parts of a url, etc.">
				<B>Non-Branching Fields</B>
			</SPAN>
		</TD>
	</TR>
	<TR>
		<TD>
			<TABLE>
				<TR>
					<TD>
						<SPAN title="Not Addressable">N/A</SPAN>
					</TD>
				</TR>
				<TR>
					<TD>C638EE</TD>
				</TR>
			</TABLE>
		</TD>
		<TD>
			<TABLE>
				<TR>
					<TD>
						<SPAN title="Not adressable in versions prior to 1.5">plotter-image</SPAN>
					</TD>
				</TR>
				<TR>
					<TD>pinkelephant</TD>
				</TR>
			</TABLE>
		</TD>
		<TD>
			<TABLE>
				<TR>
					<TD>
						<SPAN title="n for non-branching, 1 for the first non-branching field.">n1</SPAN>
					</TD>
					<TD>
						<SPAN title="n for non-branching, 2 for the second non-branching field">n2</SPAN>
					</TD>
				</TR>
				<TR>
					<TD>This is an example</TD>
					<TD>Give me more fields</TD>
				</TR>
			</TABLE>
		</TD>
	</TR>
</TABLE>

#### Usage of field addresses

[Image on hover](Image-on-hover)

[Customizing Actions for keys](Customizing-Actions)

[Formatting the key](Mal4s-Configuration-Files#legend-aka-key-field-counts)

[Hover text formatting](Mal4s-Configuration-Files#formatting-the-lines)


