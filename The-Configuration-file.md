# Bootserver behavior

Netboot can behave in different behaviors. Depending on which behavior.


| typ  | behavior | Description |
| ------------- | ------------- |  ------------- |
| PXEBootstrapServer  | 0  | Generic PXE Boot server |
| MicrosoftWindowsNT  | 1  | Windows RIS |
| IntelLCM  | 2  | Intel Lean Client Management |
| DOSUNDI  | 3  | DOS PXE boot server |
| Vendor  | 32768  |  Vendor based boot server |
| Linux  | 65532  |  Linux boot server |
| BISConfig | 65533 | Boot integrity Services  |
| WindowsDeploymentServer  | 65534  | Microsoft WDS |
| ApiTest  | 65535  | PXE API test server| 

* behavior: The behavior of the bootserver

You can send additional DHCP options like **251** for behavior "1" (Windows RIS). Option 251 is undocumented and can be used to
advice startrom.com to download a specific NTLDR (oschoice.exe) or option **254** for a specific boot.ini file.

**Note** Microsoft NBPs expects always Backslashes (\\)!

```
<?xml version="1.0" encoding="utf-8" ?>
<Netboot>
	<Configuration>
		<Services>
			<Service type="dhcp" port="67,4011" behavior="65534" timeout="30" delay="10">
				<Multicast addr="224.0.1.2" cport="40001" sport="69" startdelay="10" timeout="10" discovery="3" />
				<Bootfiles>
					<Bootfile behavior="0">Boot/#arch#/bstrap.#layer#</Bootfile>
					<Bootfile behavior="1">OSChooser\i386\startrom.n12</Bootfile>
					<Bootfile behavior="3">Boot/#arch#/dosundi.#layer#</Bootfile>
					<Bootfile behavior="65532">Boot/#arch#/pxelinux.#layer#</Bootfile>
					<Bootfile behavior="65533">Boot/#arch#/bisconfig.#layer#</Bootfile>
					<Bootfile behavior="65534">Boot\#arch#\wdsnbp.com</Bootfile>
					<Bootfile behavior="65535">Boot/#arch#/apitest.#layer#</Bootfile>
				</Bootfiles>
				<DHCP behavior="1">
					<Option id ="251" type="string">OSChooser\i386\NTLDR</Option>
					<Option id ="254" type="string">OSChooser\i386\boot.ini</Option>
				</DHCP>
				<DHCP behavior="65532">
					<Option id ="210" type="string">/linux</Option>
				</DHCP>
			</Service>
			<Service type="binl" port="44776,1638" />
			<Service type="tftp" port="69" />
		</Services>
	</Configuration>
</Netboot>
```