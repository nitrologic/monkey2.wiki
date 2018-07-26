_[[mojo3d:|mojo3d]]:[[mojo3d|mojo3d]].[[mojo3d.Entity|Entity]].CopyTo_
##### Method CopyTo:Void( copy:[[mojo3d:mojo3d.Entity|Entity]] )
Helper method for copying an entity.

1) Recursively copies all child entities.

2) Invokes OnCopy for each component attached to this entity.

3) Copies visibility.

4) Invokes Copied signal.
