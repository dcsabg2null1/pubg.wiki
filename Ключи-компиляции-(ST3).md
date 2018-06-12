**"name": "development",**
`"cmd": ["F:\\pawn-lib\\pawno\\pawncc.exe", "-i$folder\\include", "-i$folder\\source", "-i$folder", "$file", "-;+", "-d2", "-v2", "-\\)+"],`

**"name": "listing code",**
`"cmd": ["F:\\pawn-lib\\pawno\\pawncc.exe", "-i$folder\\include", "-i$folder\\source", "-i$folder", "$file", "-;+", "-l", "-v2", "-\\)+"],`

**"name": "release",**
`"cmd": ["F:\\pawn-lib\\pawno\\pawncc.exe", "-i$folder\\include", "-i$folder\\source", "-i$folder", "$file", "-;+", "-C+", "-v1", "-(+"],`
	  
**"name": "assambler code",**
`"cmd": ["F:\\pawn-lib\\pawno\\pawncc.exe", "-i$folder\\include", "-i$folder\\source", "-i$folder", "$file", "-;+", "-a", "-v2", "-\\)+"],`