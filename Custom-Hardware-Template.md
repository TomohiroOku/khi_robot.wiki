```hpp
#pragma once

#include <memory>
#include <string>
#include <vector>

#include "hardware_interface/handle.hpp"
#include "hardware_interface/hardware_info.hpp"
#include "hardware_interface/system_interface.hpp"
#include "hardware_interface/types/hardware_interface_return_values.hpp"
#include "rclcpp/macros.hpp"
#include "rclcpp_lifecycle/state.hpp"

namespace custom_hardware
{
    class CustomHardware : public hardware_interface::SystemInterface
    {
    public:
        RCLCPP_SHARED_PTR_DEFINITIONS(CustomHardware)

        hardware_interface::CallbackReturn on_init(
            const hardware_interface::HardwareInfo &info) override;

        hardware_interface::CallbackReturn on_configure(
            const rclcpp_lifecycle::State &previous_state) override;

        std::vector<hardware_interface::StateInterface> export_state_interfaces() override;

        std::vector<hardware_interface::CommandInterface> export_command_interfaces() override;

        hardware_interface::CallbackReturn on_activate(
            const rclcpp_lifecycle::State &previous_state) override;

        hardware_interface::CallbackReturn on_deactivate(
            const rclcpp_lifecycle::State &previous_state) override;

        hardware_interface::return_type read(
            const rclcpp::Time &time, const rclcpp::Duration &period) override;

        hardware_interface::return_type write(
            const rclcpp::Time &time, const rclcpp::Duration &period) override;

    private:
        // Store the command for the simulated robot
        std::vector<double> joint_commands_;
        std::vector<double> joint_states_;
    };

} // namespace custom_hardware

```

```cpp
#include "custom_hardware/custom_hardware.hpp"

#include <limits>

#include "hardware_interface/types/hardware_interface_type_values.hpp"
#include "rclcpp/rclcpp.hpp"

namespace custom_hardware
{
    hardware_interface::CallbackReturn CustomHardware::on_init(
        const hardware_interface::HardwareInfo &info)
    {
        if (
            hardware_interface::SystemInterface::on_init(info) !=
            hardware_interface::CallbackReturn::SUCCESS)
        {
            return hardware_interface::CallbackReturn::ERROR;
        }

        joint_states_.resize(info_.joints.size(), std::numeric_limits<double>::quiet_NaN());
        joint_commands_.resize(info_.joints.size(), std::numeric_limits<double>::quiet_NaN());

        return hardware_interface::CallbackReturn::SUCCESS;
    }

    hardware_interface::CallbackReturn CustomHardware::on_configure(
        const rclcpp_lifecycle::State & /*previous_state*/)
    {

        // reset values always when configuring hardware
        for (uint i = 0; i < joint_states_.size(); i++)
        {
            joint_states_[i] = 0;
            joint_commands_[i] = 0;
        }

        RCLCPP_INFO(rclcpp::get_logger("CustomHardware"), "Successfully configured!");

        return hardware_interface::CallbackReturn::SUCCESS;
    }

    std::vector<hardware_interface::StateInterface>
    CustomHardware::export_state_interfaces()
    {
        std::vector<hardware_interface::StateInterface> state_interfaces;
        for (uint i = 0; i < info_.joints.size(); i++)
        {
            state_interfaces.emplace_back(hardware_interface::StateInterface(
                info_.joints[i].name, hardware_interface::HW_IF_POSITION, &joint_states_[i]));
        }

        return state_interfaces;
    }

    std::vector<hardware_interface::CommandInterface>
    CustomHardware::export_command_interfaces()
    {
        std::vector<hardware_interface::CommandInterface> command_interfaces;
        for (uint i = 0; i < info_.joints.size(); i++)
        {
            command_interfaces.emplace_back(hardware_interface::CommandInterface(
                info_.joints[i].name, hardware_interface::HW_IF_POSITION, &joint_commands_[i]));
        }

        return command_interfaces;
    }

    hardware_interface::CallbackReturn CustomHardware::on_activate(
        const rclcpp_lifecycle::State & /*previous_state*/)
    {

        // command and state should be equal when starting
        for (uint i = 0; i < joint_states_.size(); i++)
        {
            joint_commands_[i] = joint_states_[i];
        }

        RCLCPP_INFO(rclcpp::get_logger("CustomHardware"), "Successfully activated!");

        return hardware_interface::CallbackReturn::SUCCESS;
    }

    hardware_interface::CallbackReturn CustomHardware::on_deactivate(
        const rclcpp_lifecycle::State & /*previous_state*/)
    {
        return hardware_interface::CallbackReturn::SUCCESS;
    }

    hardware_interface::return_type CustomHardware::read(
        const rclcpp::Time & /*time*/, const rclcpp::Duration & /*period*/)
    {
        return hardware_interface::return_type::OK;
    }

    hardware_interface::return_type custom_hardware::CustomHardware::write(
        const rclcpp::Time & /*time*/, const rclcpp::Duration & /*period*/)
    {
        return hardware_interface::return_type::OK;
    }

} // namespace custom_hardware

#include "pluginlib/class_list_macros.hpp"

PLUGINLIB_EXPORT_CLASS(
    custom_hardware::CustomHardware, hardware_interface::SystemInterface)
```