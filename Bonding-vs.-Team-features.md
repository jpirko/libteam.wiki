<table>
<tr>
<th>Feature</th><th>Bonding</th><th>Team</th>
<tr>
    <td>broadcast TX policy</td>
    <td><div class="highlight"><strong class="nb"><em>Yes</em></strong></div></td>
    <td><div class="highlight"><strong class="nb"><em>Yes</em></strong></div></td>
</tr>
<tr>
  <td>round-robin TX policy</td>
  <td><div class="highlight"><strong class="nb"><em>Yes</em></strong></div></td>
  <td><div class="highlight"><strong class="nb"><em>Yes</em></strong></div></td>
</tr>
<tr>
  <td>active-backup TX policy</td>
  <td><div class="highlight"><strong class="nb"><em>Yes</em></strong></div></td>
  <td><div class="highlight"><strong class="nb"><em>Yes</em></strong></div></td>
</tr>
<tr>
  <td>LACP (802.3ad) support</td>
  <td><div class="highlight"><strong class="nb"><em>Yes</em></strong></div></td>
  <td><div class="highlight"><strong class="nb"><em>Yes</em></strong></div></td>
</tr>
<tr>
  <td>Hash-based TX policy</td>
  <td><div class="highlight"><strong class="nb"><em>Yes</em></strong></div></td>
  <td><div class="highlight"><strong class="nb"><em>Yes</em></strong></div></td>
</tr>
<tr>
  <td>Highly customizable hash function setup</td>
  <td><em>No</em></td>
  <td><div class="highlight"><strong class="nb"><em>Yes</em></strong></div></td>
</tr>
<tr>
  <td>TX load-balancing support (TLB)</td>
  <td><div class="highlight"><strong class="nb"><em>Yes</em></strong></div></td>
  <td><div class="highlight"><strong class="nb"><em>Yes</em></strong></div></td>
</tr>
<tr>
  <td>RX load-balancing support (ALB)</td>
  <td><div class="highlight"><strong class="nb"><em>Yes</em></strong></div></td>
  <td>Planned</td>
</tr>
<tr>
  <td>RX load-balancing support (ALB) in bridge or openvswitch</td>
  <td><em>No</em></td>
  <td>Planned</td>
</tr>
<tr>
  <td>LACP hash port select</td>
  <td><div class="highlight"><strong class="nb"><em>Yes</em></strong></div></td>
  <td><div class="highlight"><strong class="nb"><em>Yes</em></strong></div></td>
</tr>
<tr>
  <td>load-balancing for LACP support</td>
  <td><em>No</em></td>
  <td><div class="highlight"><strong class="nb"><em>Yes</em></strong></div></td>
</tr>
<tr>
  <td>Ethtool link monitoring</td>
  <td><div class="highlight"><strong class="nb"><em>Yes</em></strong></div></td>
  <td><div class="highlight"><strong class="nb"><em>Yes</em></strong></div></td>
</tr>
<tr>
  <td>ARP link monitoring</td>
  <td><div class="highlight"><strong class="nb"><em>Yes</em></strong></div></td>
  <td><div class="highlight"><strong class="nb"><em>Yes</em></strong></div></td>
</tr>
<tr>
  <td>NS/NA (IPV6) link monitoring</td>
  <td><em>No</em></td>
  <td><div class="highlight"><strong class="nb"><em>Yes</em></strong></div></td>
</tr>
<tr>
  <td>ports up/down delays</td>
  <td><div class="highlight"><strong class="nb"><em>Yes</em></strong></div></td>
  <td><div class="highlight"><strong class="nb"><em>Yes</em></strong></div></td>
</tr>
<tr>
  <td>port priorities and stickiness ("primary" option enhancement)</td>
  <td><em>No</em></td>
  <td><div class="highlight"><strong class="nb"><em>Yes</em></strong></div></td>
</tr>
<tr>
  <td>separate per-port link monitoring setup</td>
  <td><em>No</em></td>
  <td><div class="highlight"><strong class="nb"><em>Yes</em></strong></div></td>
</tr>
<tr>
  <td>multiple link monitoring setup</td>
  <td><span style="color: orange"><em>Limited</em></span></td>
  <td><div class="highlight"><strong class="nb"><em>Yes</em></strong></div></td>
</tr>
<tr>
  <td>lockless TX/RX path</td>
  <td><em>No</em>(rwlock)</td>
  <td><div class="highlight"><strong class="nb"><em>Yes</em></strong></div>(RCU)
</td>
</tr>
<tr>
  <td>VLAN support</td>
  <td><div class="highlight"><strong class="nb"><em>Yes</em></strong></div></td>
  <td><div class="highlight"><strong class="nb"><em>Yes</em></strong></div></td>
</tr>
<tr>
  <td>user-space runtime control</td>
  <td><span style="color: orange"><em>Limited</em></span></td>
  <td><span style="color: green"><em>Full</em></span>
</td>
</tr>
<tr>
  <td>Logic in user-space</td>
  <td><em>No</em></td>
  <td><div class="highlight"><strong class="nb"><em>Yes</em></strong></div></td>
</tr>
<tr>
  <td>Extensibility</td>
  <td><span style="color: red"><em>Hard</em></span></td>
  <td><span style="color: green"><em>Easy</em></span>
</td>
</tr>
<tr>
  <td>Modular design</td>
  <td><em>No</em></td>
  <td><div class="highlight"><strong class="nb"><em>Yes</em></strong></div></td>
</tr>
<tr>
  <td>Performance overhead</td>
  <td><span style="color: orange"><em>Low</em></span></td>
  <td><span style="color: green"><em>Very Low</em></span>
</td>
</tr>
<tr>
  <td>D-Bus interface</td>
  <td><em>No</em></td>
  <td><div class="highlight"><strong class="nb"><em>Yes</em></strong></div></td>
</tr>
<tr>
  <td>ØMQ interface</td>
  <td><em>No</em></td>
  <td><div class="highlight"><strong class="nb"><em>Yes</em></strong></div></td>
</tr>
<tr>
  <td>multiple device stacking</td>
  <td><div class="highlight"><strong class="nb"><em>Yes</em></strong></div></td>
  <td><div class="highlight"><strong class="nb"><em>Yes</em></strong></div></td>
</tr>
<tr>
  <td>zero config using LLDP</td>
  <td><em>No</em></td>
  <td>Planned</td>
</tr>



</table>