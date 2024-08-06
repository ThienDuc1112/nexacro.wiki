Welcome to the nexacro wiki!
tutorial to add and update data in dataset through a grid!!!
#####

this.btnSubmit_onclick = function(obj:nexacro.Button,e:nexacro.ClickEventInfo)
{
	if(this.EditID.value != null){
		var ds = this.Dataset00;
		var foundRow = ds.findRowExpr("ID =='" + this.EditID.value + "'");
		this.Dataset00.setColumn(foundRow, "Name",this.EditName.value);
		this.Dataset00.setColumn(foundRow, "DateOfBirth",this.CalendarDoB.value);
		this.Dataset00.setColumn(foundRow, "Gender",this.RadioGender.value);
		this.Dataset00.setColumn(foundRow, "Career",this.ComboCareer.value);

	}else{
		var newRow = this.Dataset00.addRow();
		var cur = nexacro.getEnvironmentVariable("Env_Variable0");
		this.Dataset00.setColumn(newRow, "ID",cur);
		cur++;
		nexacro.setEnvironmentVariable("Env_Variable0",cur);
		this.Dataset00.setColumn(newRow, "Name",this.EditName.value);
		this.Dataset00.setColumn(newRow, "DateOfBirth",this.CalendarDoB.value);
		this.Dataset00.setColumn(newRow, "Gender",this.RadioGender.value);
		this.Dataset00.setColumn(newRow, "Career",this.ComboCareer.value);
	}
	this.EditID.set_value(null);
};

this.Grid00_oncellclick = function(obj:nexacro.Grid,e:nexacro.GridClickEventInfo)
{
	  var row = e.row;
	  var ds = this.Dataset00;
	  this.EditID.set_value(ds.getColumn(row,"ID"));
	  this.EditName.set_value(ds.getColumn(row, "Name"));
	  this.CalendarDoB.set_value(ds.getColumn(row, "DateOfBirth"));
	  this.RadioGender.set_value(ds.getColumn(row, "Gender"));
	  this.ComboCareer.set_value(ds.getColumn(row, "Career"));
};

