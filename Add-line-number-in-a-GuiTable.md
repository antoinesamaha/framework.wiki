# Add a Column number column in a table

In a Table you sometimes need to display a line number just like excel sheets do. To get the bellow result:

![Table with line number column](https://user-images.githubusercontent.com/13471679/41084481-0592d060-6a3d-11e8-8d06-db218b5e1235.png)

Just add this line "<TableColumn name="_LINE_NUMBER" />" under your GuiTable tag like bellow:

`	
        <GuiTable title="Employees" name="DB_TABLE_NAME_TABLE" dataPath="DATAROOT" width="100%" height="99%">
                <TableColumn name="_LINE_NUMBER" />
		<TableColumn name="FirstName" caption="FirstName" link="true"/>
		<TableColumn name="LastName" caption="LastName" link="true"/>
		<TableColumn name="StartShift" caption="StartShift" />
		<TableColumn name="EndShift" caption="EndShift" />
	</GuiTable>
`

![Table with line number column](https://user-images.githubusercontent.com/13471679/41084481-0592d060-6a3d-11e8-8d06-db218b5e1235.png)