# HomeWizard Templates
Templates for Zabbix

Import these two templates into Zabbix
Link the templates to a new host for the P1 Meter or a single phase kWh meter, though I added the values for triple phase meter, so that one might work too (not tested).
The templates have also a dashboard, you can call from the host its context menu. Be aware that the templates are based on the {HOST.IP} macro. So on the host you need to add the host ip number.

# Example of Dashboard of the P1 Meter
<img width="1056" height="766" alt="image" src="https://github.com/user-attachments/assets/18b1d223-7caa-47f4-81a9-6d653e6aedf2" />

# Example of the Dashboard of the kWh meter
<img width="1299" height="871" alt="image" src="https://github.com/user-attachments/assets/859ece49-e1a0-4956-a226-84f51ccf0f6f" />


The templates are created with Zabbix 7.0.33 LTS
