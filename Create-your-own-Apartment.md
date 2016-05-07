# How to Create a Custom/Add-On Apartment?

I'll guide you step by step to create a Custom/Add-On Apartment. 

First you need to Add Reference SinglePlayerApartment.dll & INMNative.dll.

## Add Reference
![](http://i.imgur.com/DvZ2hNw.jpg)
```vb
Imports INMNativeUI
Imports SinglePlayerApartment
Imports SinglePlayerApartment.INMNative
Imports SinglePlayerApartment.SinglePlayerApartment
Imports SinglePlayerApartment.TenCarGarage
Imports SinglePlayerApartment.Wardrobe
```

## Declare
```vb
Public Shared Apartment As Apartment
Public Shared BuyMenu, ExitMenu, GarageMenu As UIMenu
Public Shared _menuPool As MenuPool
```

## Under Public Sub New()
            Apartment = New Apartment("7302 San Andreas Ave. Apt. ", "3", 396000)
            Apartment.Name = ReadCfgValue("SAAA3Name", langFile)
            Apartment.Description = ReadCfgValue("SAAA3Desc", langFile)
            Apartment.Owner = ReadCfgValue("SAAA3Owner", saveFile)
            Apartment.Entrance = New Vector3(-467.068, -679.5209, 32.71051)
            Apartment.Save = New Vector3(-474.3249, -711.4752, 47.19847)
            Apartment.TeleportInside = New Vector3(-477.3131, -695.3513, 53.4058)
            Apartment.TeleportOutside = New Vector3(-467.9712, -676.9213, 32.71631)
            Apartment.ApartmentExit = New Vector3(-477.0502, -692.209, 53.3058)
            Apartment.Wardrobe = New Vector3(-468.7397, -710.7102, 47.20931)
            Apartment.GarageEntrance = New Vector3(-504.8584, -741.2202, 32.11877)
            Apartment.GarageOutside = New Vector3(-505.0308, -749.8248, 31.78029)
            Apartment.GarageOutHeading = 180.1597
            Apartment.CameraPosition = New Vector3(-405.692, -648.4352, 48.057)
            Apartment.CameraRotation = New Vector3(7.220088, 0, 126.9862)
            Apartment.CameraFOV = 50.0
            Apartment.Interior = New Vector3(-477.221924, -693.967834, 53.4057999)
            Apartment.WardrobeHeading = 358.5104
            Apartment.IsAtHome = False
            Apartment.GaragePath = Application.StartupPath & "\scripts\SAAA\apt_3\"
            Apartment.SaveFile = "SAAA3Owner"
            Apartment.Enabled = True
            Apartment.InteriorID = Apartment.GetInteriorID(Apartment.Interior)