this.btnDelete_onclick = function(obj:nexacro.Button,e:nexacro.ClickEventInfo)
{
    var objChildFrame = new ChildFrame();  
    objChildFrame.init("childframe00", 0, 0, 300, 300, null, null);
    objChildFrame.set_border("1px solid #999999");
    objChildFrame.set_showstatusbar(true);
    objChildFrame.set_openalign('center middle');
    objChildFrame.set_resizable(true);
    objChildFrame.set_background("#ffffff");
    objChildFrame.set_titletext(objChildFrame.width+"*"+objChildFrame.height);    
    objChildFrame.addEventHandler( "onsize", this.ChildFrame00_onsize, this);
	objChildFrame.set_formurl("Base/notificationPopup.xfdl");
	
    objChildFrame.showModal(this.getOwnerFrame(), {minsize:'150', maxsize:'400'});
}