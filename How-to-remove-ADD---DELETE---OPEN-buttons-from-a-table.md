# Introduction

On top of the gui tables as well as in their popup menus we have by default the buttons and actions that allow to ADD/DELETE/OPEN FocObjects (Rows or Entities)

![image](https://user-images.githubusercontent.com/13471679/40348625-dace6aac-5dac-11e8-95ca-2456efb070db.png)

There are 2 ways to control the visibility of these buttons:
* Using the Form XML table tag attributes.
* Using the FORM code.

## Using the Form XML table tag attributes

`<GuiTable openEnabled="false" addEnabled="false" deleteEnabled="false">`

## Using the FORM code

In the class coupled with your XML extending FocXMLLayout you can type the following:

`	@Override
	protected void afterLayoutConstruction() {
		super.afterLayoutConstruction();
		
		PortalAppGroup group = PortalAppGroup.getCurrentAppGroup();
		if(group.getUserAccess() < FocObject.PROPERTY_RIGHT_READ_WRITE) {
			TableTreeDelegate delegate = getTableTreeDelegate();
			if(delegate != null) {
				delegate.setAddEnabled(false);
				delegate.setDeleteEnabled(false);
				delegate.refreshEditable();
			}
		}
	}

	private FVTableWrapperLayout getTableWrapperLayout() {
		return (FVTableWrapperLayout) getComponentByName("_PortalUsers");
	}

	private TableTreeDelegate getTableTreeDelegate() {
		return getTableWrapperLayout() != null ? getTableWrapperLayout().getTableTreeDelegate() : null;
	}`


`
        @Override
	protected void afterLayoutConstruction() {
		super.afterLayoutConstruction();
		
		PortalAppGroup group = PortalAppGroup.getCurrentAppGroup();
		if(group.getUserAccess() < FocObject.PROPERTY_RIGHT_READ_WRITE) {
			TableTreeDelegate delegate = getTableTreeDelegate();
			if(delegate != null) {
				delegate.setAddEnabled(false);
				delegate.setDeleteEnabled(false);
				delegate.refreshEditable();
			}
		}
	}

	private FVTableWrapperLayout getTableWrapperLayout() {
		return (FVTableWrapperLayout) getComponentByName("_PortalUsers");
	}

	private TableTreeDelegate getTableTreeDelegate() {
		return getTableWrapperLayout() != null ? getTableWrapperLayout().getTableTreeDelegate() : null;
	}
`
