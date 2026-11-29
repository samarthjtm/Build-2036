"""
GridSense AI — Autonomous Edge Microgrid Copilot (Single-File Prototype)
Built for BUILD 2036 (11th TiE Global Summit Hackathon) — Climate & Clean Energy.

Run:
    python gridsense_ai.py
"""

from dataclasses import dataclass
import math


@dataclass
class GridSnapshot:
    hour: int
    solar_kw: float
    base_load_kw: float
    transformer_limit_kw: float = 120.0
    battery_soc_kwh: float = 40.0
    battery_capacity_kwh: float = 100.0


@dataclass
class DispatchDecision:
    hour: int
    battery_delta_kw: float      # Positive = charge, Negative = discharge
    ev_charge_kw: float          # Deferrable EV load scheduled
    curtailed_solar_kw: float    # Surplus solar that could not be absorbed
    net_transformer_kw: float    # Resulting load on local transformer


def forecast_next_step(hour: int, battery_soc_kwh: float = 40.0) -> GridSnapshot:
    """Generates a deterministic 24-hour solar and transformer load profile."""
    daylight = max(0.0, math.sin(math.pi * (hour - 6) / 12)) if 6 <= hour <= 18 else 0.0
    solar_kw = round(140.0 * (daylight ** 1.3), 2)
    evening_peak = 35.0 * math.exp(-((hour - 19) ** 2) / 6.0)
    base_load_kw = round(55.0 + evening_peak + 8.0 * math.sin(hour / 3.0), 2)

    return GridSnapshot(
        hour=hour,
        solar_kw=solar_kw,
        base_load_kw=base_load_kw,
        battery_soc_kwh=battery_soc_kwh,
    )


def run_multi_agent_dispatch(snap: GridSnapshot, ev_demand_kw: float = 25.0) -> DispatchDecision:
    """Coordinates Solar, Battery, and EV load agents to protect transformer limits."""
    available_battery_room = max(0.0, snap.battery_capacity_kwh - snap.battery_soc_kwh)
    max_charge_kw = min(45.0, available_battery_room)
    max_discharge_kw = min(45.0, snap.battery_soc_kwh)

    # 1. Absorb excess solar into EV load & battery storage when solar exceeds baseline load
    surplus = max(0.0, snap.solar_kw - snap.base_load_kw)
    if surplus > 0:
        ev_scheduled = min(ev_demand_kw, surplus)
    elif snap.hour in (1, 2, 3, 4, 13, 14):
        ev_scheduled = min(ev_demand_kw, max(0.0, snap.transformer_limit_kw - snap.base_load_kw))
    else:
        ev_scheduled = 0.0

    remaining_surplus = max(0.0, surplus - ev_scheduled)
    battery_charge = min(max_charge_kw, remaining_surplus)
    curtailed = round(max(0.0, remaining_surplus - battery_charge), 2)

    # 2. Discharge battery during high net load to keep transformer within safe limits
    projected_load = snap.base_load_kw + ev_scheduled - snap.solar_kw + battery_charge
    battery_discharge = 0.0
    if projected_load > snap.transformer_limit_kw:
        needed = projected_load - snap.transformer_limit_kw
        battery_discharge = min(max_discharge_kw, needed)

    net_load = round(projected_load - battery_discharge, 2)
    battery_delta = round(battery_charge - battery_discharge, 2)

    return DispatchDecision(
        hour=snap.hour,
        battery_delta_kw=battery_delta,
        ev_charge_kw=round(ev_scheduled, 2),
        curtailed_solar_kw=curtailed,
        net_transformer_kw=net_load,
    )


def simulate_day() -> None:
    """Runs a 24-hour microgrid simulation and prints summary metrics."""
    soc = 40.0
    total_curtailed = 0.0
    peak_load = 0.0

    print("Hour | Solar(kW) | Base(kW) | EV(kW) | BattDelta(kW) | Curtailed(kW) | NetLoad(kW)")
    print("-" * 88)

    for hr in range(24):
        snap = forecast_next_step(hr, battery_soc_kwh=soc)
        decision = run_multi_agent_dispatch(snap)
        soc = max(0.0, min(snap.battery_capacity_kwh, soc + decision.battery_delta_kw))
        total_curtailed += decision.curtailed_solar_kw
        peak_load = max(peak_load, decision.net_transformer_kw)

        print(
            f"{hr:02d}   | {snap.solar_kw:9.2f} | {snap.base_load_kw:8.2f} | "
            f"{decision.ev_charge_kw:6.2f} | {decision.battery_delta_kw:13.2f} | "
            f"{decision.curtailed_solar_kw:13.2f} | {decision.net_transformer_kw:12.2f}"
        )

    print("-" * 88)
    print(f"Total Curtailed Solar: {total_curtailed:.2f} kWh | Peak Net Transformer Load: {peak_load:.2f} kW")


if __name__ == "__main__":
    simulate_day()
    
