# Pandapower to EnerGNN

*Converts **pandapower** networks into **EnerGNN** graphs.*

This helper package is part of the [EnerGNN](https://github.com/energnn/energnn) project.
It provides element converters for pandapower tables and ready-to-use converters for AC
load flow inputs and outputs. The `Converter` and `ElementsConverter` base classes live in
`energnn.converter` and are also re-exported by this package.

## Installation

Requires Python 3.11 or later, `energnn>=0.4.0` and `pandapower>=3.0.0`.
After publication, install the package with:

```shell
pip install pandapower-to-energnn
```

## Basic Usage

An EnerGNN converter extracts pandas tables from a pandapower network and assembles an
`energnn.graph.Graph`. Each entry in its `elements_converter_dict` describes one class of
hyper-edges, with *ports* identifying connection points and *features* providing numerical
values.

The ready-to-use input converter describes the AC load flow problem. The output converter
reads the solved values from pandapower's `res_*` tables, so run a load flow first:

```python
import pandapower as pp
import pandapower.networks as pn
from energnn.graph import Graph
from pandapower_to_energnn import ACLoadFlowInputConverter, ACLoadFlowOutputConverter

net = pn.case14()
pp.runpp(net)

input_converter = ACLoadFlowInputConverter()
output_converter = ACLoadFlowOutputConverter()
input_graph: Graph = input_converter(net=net)
output_graph: Graph = output_converter(net=net)
```

Use `input_converter.get_structure()` and `output_converter.get_structure()` to obtain
the corresponding graph structures without converting a network. The output configuration
contains features only; connectivity is provided by the input graph.

## Ready-to-use AC Load Flow Configurations

Both configurations cover buses, lines, loads, external grids, generators, static
generators, shunts and two-winding transformers. They are defined in
`pandapower_to_energnn.ready_to_use.ac_load_flow`:

| Hyper-edge class | Input ports | Input features | Output features |
| --- | --- | --- | --- |
| `buses` | `energnn_adress` | — | `vm_pu` |
| `lines` | `from_bus`, `to_bus` | `r_ohm`, `x_ohm`, `c_nf`, `max_i_ka` | `p_from_mw`, `q_from_mvar`, `i_from_ka`, `p_to_mw`, `q_to_mvar`, `i_to_ka` |
| `loads` | `bus` | `p_mw`, `q_mvar`, `in_service` | `p_mw`, `q_mvar` |
| `ext_grids` | `bus` | `vm_pu`, `va_degree`, `in_service` | `p_mw`, `q_mvar` |
| `gens` | `bus` | `vm_pu`, `p_mw`, `in_service` | `q_mvar`, `va_degree` |
| `sgens` | `bus` | `p_mw`, `q_mvar`, `in_service` | `p_mw`, `q_mvar` |
| `shunts` | `bus` | `p_mw`, `q_mvar`, `in_service`, `step` | `p_mw`, `q_mvar` |
| `trafos` | `hv_bus`, `lv_bus` | `vk_percent`, `vkr_percent`, `tap_pos` | `p_hv_mw`, `q_hv_mvar`, `i_hv_ka`, `p_lv_mw`, `q_lv_mvar`, `i_lv_ka` |

`energnn_adress` is the actual column name used by the bus converters: it is derived from
the integer pandapower bus index and matches the bus references of connected elements.
The line converter computes `r_ohm`, `x_ohm` and `c_nf` by multiplying the corresponding
per-kilometre values by `length_km`. Output features come from the corresponding `res_*`
tables; the default bus output omits the phase angle.

## Custom Configurations

Subclass `Converter` and define an `elements_converter_dict` mapping graph classes to
element converters. Each element converter takes a list of port columns and a list of
feature columns; either list can be `None`, but not both. The element classes are available
in `pandapower_to_energnn.elements`.

```python
from pandapower_to_energnn import Converter, elements

class SmallConverter(Converter):
    elements_converter_dict = {
        "buses": elements.BusConverter(["energnn_adress"], None),
        "lines": elements.LineConverter(["from_bus", "to_bus"], ["r_ohm", "x_ohm"]),
        "loads": elements.LoadConverter(["bus"], ["p_mw", "q_mvar"]),
    }

graph = SmallConverter()(net=net)
```

In addition to the input converters shown above, `ExtGridConverter`, `GenConverter`,
`SgenConverter`, `ShuntConverter` and `TrafoConverter` read their respective network
tables. The corresponding `ResBusConverter`, `ResLineConverter`, `ResLoadConverter`,
`ResExtGridConverter`, `ResGenConverter`, `ResSgenConverter`, `ResShuntConverter` and
`ResTrafoConverter` read result tables.

## Custom Tables

For another network table, subclass `NetworkElementsConverter` and set `_net_table` to
its key. For derived data or custom joins, subclass `ElementsConverter` and implement
`_get_table` to return a pandas DataFrame. For example:

```python
from pandapower_to_energnn import ElementsConverter

class SquaredVoltageBusConverter(ElementsConverter):
    def _get_table(self, *, net, **kwargs):
        df = net.res_bus.copy()
        df["energnn_adress"] = df.index.astype(int)
        df["squared_vm_pu"] = df["vm_pu"] ** 2
        return df

converter = SquaredVoltageBusConverter(["energnn_adress"], ["squared_vm_pu"])
ports, features = converter(net=net)
```

This example reads results, so `pp.runpp(net)` must have been run beforehand.

## Development

Using [uv](https://docs.astral.sh/uv/), install the development dependencies and run the
tests with:

```shell
uv sync --group dev
uv run pytest
```

Formatting and linting:

```shell
uv run black src tests
uv run flake8 src tests
```

An interactive example is available in `demos/demo_ac_load_flow_graph_conversion.ipynb`.

## License

This project is distributed under the Mozilla Public License 2.0; see [LICENSE](LICENSE).
